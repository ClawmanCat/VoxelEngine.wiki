## Instances & Connections
The engine can be used in both a singleplayer as well as a multiplayer configuration. Each side, client, server or an unified combination of both, is known as an `instance`. Each instance contains the ECS, as well as information about any other instances connected to it. The engine contains three different types of instance:
- Direct instantiations of the `instance` base class are known as *unified instances*. These are used in situations where having a separate client and server is not desirable.
- A `client` is an instance made to be connected to a single other instance (the server).
- A `server` is an instance made to be connected to many other instances (the clients).

Note that all information below only applies to `client` and `server` instances. In the case of unified instances no synchronization is required.

Except for unified instances, each instance class accepts one or more `message_handler` objects, representing a connection to some other instance. This can be a local connection within the application itself, or a socket connection connecting two instances over the internet.
The engine offers several utility functions to manage the creation of such connections:

#### Creating a local connection
```c++
auto client_instance = make_shared<client>();
auto server_instance = make_shared<server>();
connect_local(*client_instance, *server_instance);
```

#### Creating a socket connection
```c++
std::string hostname = ...; // Hostname for the server.
u16 port = ...;             // Port the server is hosted on.

// In the server application:
auto server_instance = make_shared<server>();
host_server(*server_instance, port);

// In the client application:
auto client_instance = make_shared<client>();
connect_remote(*client_instance, hostname, port);
```

#### Hosting a locally-running server:
Note that a server can be simultaneously hosted as well as connected locally, allowing a locally running game to also accept remote connections at the same time:
```c++
auto client_instance = make_shared<client>();
auto server_instance = make_shared<server>();
connect_local(*client_instance, *server_instance);
host_server(*server_instance, port);
```

The engine does not currently attempt to do any kind of NAT-traversal, so port-forwarding is a requirement when hosting a server to be accessed over the internet.

## Messages and the MTR
Internally, instances communicate with messages. Each instance has a `message_type_registry` (MTR), which maps message types to the data types contained within said messages. The engine internally assures that both sides of the connection agree on this mapping.
New message types can be declared by simply adding them to the instance's MTR, but they are also automatically registered when first sending a message or adding a message handler:
```c++
struct my_message { int x, y; };

// Server-side:
instance_id remote = ...;
server->get_connection(remote)->send_message("my_message", my_message { ... });                 // OK.
server->get_connection(remote)->send_message("my_message", 3);                                  // Assert fail: inconsistent message type.

// Client-side:
client->get_server_connection()->add_handler("my_message", [] (const int& msg) { ... });        // Assert fail: inconsistent message type.
client->get_server_connection()->add_handler("my_message", [] (const my_message& msg) { ... }); // OK.
```
Note that all methods that take a parameter of type `mtr_identifier auto`, will accept both the name of the message type, as well as the MTR ID:
```c++
const auto& msg_type = server->get_mtr().get_type("my_message");
server->get_connection(remote)->send_message(msg_type.id, my_message { ... });
```

#### Core Messages
Several message types are pre-registered by the engine. These are known as *core message types* and are automatically registered on any instance using the same MTR ID. These include message types to synchronize the MTR between both sides and to perform ECS synchronization. It is not possible for users to add new core message types. A list of core message types can be found in `VoxelEngine/clientserver/core_messages`.

#### Bypassing the Message System
It is possible to create messages that are completely ignored by the engine's messaging system, for example to send data over the underlying socket connection directly in the case of a multiplayer setup. This is done by adding the `msg_ignore_this` MTR ID to the message, which can be done by calling `make_message_ignored`. The other side can remove this tag from the message again by calling `make_message_unignored`:
```c++
// Server-side:
session_id remote = ...;

auto server_conn = server->get_object<shared<connection::socket_server>>("ve.connection");
server_conn->get_session(remote)->add_one_time_handler([] (const connection::message_received_event& e) {
   if (is_message_ignored(e.message)) {
      auto msg = serialize::from_bytes<my_message>(make_message_unignored(e.message));
      do_stuff(msg);
   }
});

// Client-side:
auto bytes = serialize::to_bytes(my_message { ... });
make_message_ignored(bytes);

auto client_conn = client->get_object<shared<connection::socket_client>>("ve.connection");
client_conn->get_session()->send_message(bytes);
```

## ECS Synchronization
After a connection has been made, it is usually desirable to synchronize part or all of the server ECS state to the client, or sometimes even the other way around. The engine offers various systems that can be added to the ECS to facilitate automatic synchronization of entities and their components.  
Synchronization happens according to several key rules:
- The server decides what entities exist. The client may not add or remove entities itself.
- Each client has a view containing either some or all entities on the server (determined by the `system_entity_visibility` ECS system). The client cannot access or modify entities not contained in this view.
- Each side has a `change_validator` containing rules on what changes the other side may make to the local state. The default behaviour is for the server to deny all changes made by clients, and for the client to accept all changes made by the server.
- No components are synchronized unless a `system_synchronizer` is added to synchronize said components. Both sides of the connection can add such a system, but any changes sent are subject to the approval of the other side's `change_validator`.

#### Entity Visibility
Entity visibility is managed by the `system_entity_visibility` ECS system. When this system is created, a rule must be provided to determine what entities are visible to what remotes:
```c++
auto [vis_sys_id, vis_sys] = server_instance->add_system(system_entity_visibility<>{
   [] (const registry& r, entt::entity e, const message_handler* conn) -> bool { ... }
});
```
To get the visibility of entities managed by the system, two methods are provided:
- `visibility_for_remote` returns a view of all entities that were visible to the remote the last time the system was updated. For each entity a `visibility_status` is provided, which is either `INVISIBLE`, `VISIBLE`, `BECAME_VISIBLE` or `BECAME_INVISIBLE`.
- `is_visible` returns whether or not a given entity is visible to the given remote. If the entity was not present in the ECS the last time the system was updated, the rule is invoked directly to retrieve the visibility status.

#### Component Synchronization
To actually synchronize components, the `system_synchronizer` ECS system is used. The system accepts a list of component types to synchronize, as well as a list of required and excluded tags. The tags themselves are not synchronized.
```c++
using synced_components = meta::pack<transform_component, motion_component, voxel_component>;
auto [sync_sys_id, sync_sys] = server_instance->add_system(system_synchronizer<synced_components>(vis_sys));
```
Components synchronized by the `system_synchronizer` must be:
- Serializable using `serialize::to_bytes` and `serialize::from_bytes` or be [*partially synchronizable*](https://github.com/ClawmanCat/VoxelEngine/wiki/Client-&-Server#partial-synchronization). Most types will already be serializable by default, but a custom serializer can also be provided.
- Not marked with `non_synchronizable_tag`.

To save bandwidth, components are only synchronized when they are added, removed or changed. When components are added or removed, this information is synchronized immediately. When components are changed, a synchronization interval is used to reduce bandwidth for very rapidly changing components. This interval can be set on a per-component basis.
```c++
sync_sys.set_sync_rate<transform_component>(10ms);
```

Just like the `system_entity_visibility` can be used to determine the visibility of an entity on a per-instance basis, the `system_synchronizer` can be used to further reduce synchronized information by excluding components on a per-instance, per-entity and per-component basis. This can be achieved using the `add_per_entity_rule` method:
```c++
auto sync_rule = [] (instance_id remote, registry& r, entt::entity e, const auto& component) {
   return !component.is_secret;
};

sync_sys.add_per_entity_rule<
   decltype(sync_rule),
   potentially_secret_component,        // Affected component type.
   meta::pack<dont_sync_secrets_tag>,   // (Optional) Entity must have required tags to be affected by rule.
   meta::pack<always_sync_secrets_tag>  // (Optional) Entity must not have excluded tags to be affected by rule.
>(sync_rule);
```
Note that per-entity rules must be invoked for every entity matching the given component set every time the system is updated. This makes this method more performance-intensive than simply adding an exclude tag to the system. As such, the latter should be preferred when possible.

#### Change Validation
Whenever a change is received from a remote instance, the `change_validator` is invoked to verify whether or not that instance is allowed to make said change to the local state. The default behaviour is for the client to accept all changes from the server, and for the server to deny all changes from its clients. This behaviour can be modified by adding rules to the system:
```c++
// Allow players to update their own position.
auto rule = [] (instance_id remote, const registry& r, entt::entity e, const auto* old_val, const auto* new_val) {
   if (!old_value || !new_value) return false; // Adding or removing components is not allowed.

   // Check if entity is a player, then check if its the same player making the change.
   if (const auto* player_tag = r.template try_get_component<typename player::player_controller>(e); player_tag) {
      if (player_tag->controlled_by == remote) {
         return check_valid_motion(r, e, old_val, new_val); // Check if this is a valid motion.
      }
   }

   return false;
}

server_instance->get_validator().add_rule_for<transform_component>(rule);
```

Additionally, a `change_validator` accepts a `system_entity_visibility` that it can use to automatically deny changes to entities the remote instance cannot see, and a `system_synchronizer` to automatically set a behaviour for all synchronized components:
```c++
server_instance->get_validator().set_visibility_system(&vis_sys);
server_instance->get_validator().set_default_for_synced_components(&sync_sys, change_result::FORBIDDEN);
```

#### Remote Initialization
Quite often, it is desirable to run some form of entity constructor on the remote instance when the entity is first synchronized, for example to add a mesh component to an entity on the client side after synchronizing it from the server. This can be done using `system_remote_initializer`. The system maps component types to initializer functions. When a component of such a type is first added, the initializer is invoked:
```c++
auto [init_id, init_sys] = client_instance->add_system(system_remote_initializer {});

init_sys.add_initializer<entity_cat_tag>([] (registry& r, entt::entity e, const entity_cat_tag& cmp) {
   r.set_component(e, mesh_component { get_cat_mesh() });
});
```

#### Partial Synchronization
For more complex components, it is not always desirable to synchronize by serializing the entire component. Instead a messaging system can be used using the `partially_synchronizable` CRTP interface. This provides the component with methods to either send a message to a given remote, or broadcast a message to all remotes that have visibility of entity containing the component. A separate method must be provided to handle such messages on the instance of the component on the remote instance.
```c++
class big_component : public partially_synchronizable<big_component> {
   struct int_changed_message { u32 index; u32 value; };
public:
   void set_int(u32 where, u32 value) {
      my_ints[where] = value;
      broadcast_message(int_changed_message { where, value });
   }

   template <typename Msg> void on_message_received(const Msg& msg, instance_id remote) {
      if constexpr (std::is_same_v<Msg, int_changed_message>) {
         my_ints[msg.index] = msg.value;
      }
   } 
private:
   std::array<u32, 1'000'000> my_ints;
};
```

Additionally, `partially_synchronizable` provides the following callbacks that may be overloaded:
- `on_component_added_wrapped`: replaces `on_component_added`, since it is used as a base class method.
- `on_added_to_remote`: invoked when the component is added to a remote instance.
- `on_removed_from_remote`: invoked when the component is removed from a remote instance.

Note that `partially_synchronizable` types must be default constructible so they can be constructed on the remote, or manually overload `to_bytes` and `from_bytes` to provide a way to perform said remote initialization. Additionally `partially_synchronizable` types must still be added to a `system_synchronizer` in order to perform synchronization.