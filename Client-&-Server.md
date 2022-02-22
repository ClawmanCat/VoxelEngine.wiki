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
TODO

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
TODO

#### Remote Initialization
TODO

#### Partial Synchronization
TODO