## Overview
The engine's ECS is based on a modified version of [Skypjack's ENTT library](https://github.com/skypjack/entt). Specifically, the engine uses [this](https://github.com/ClawmanCat/entt) fork of said library. 
To summarize this design pattern, instead of having some central entity class from which all objects in the world derive, an entity within the engine is simply an unique identifier. Components can be associated with this identifier at runtime to add data to an entity. Systems iterate over all instances of one or more of these components to add functionality.

## The Registry
Entities, components and systems are stored in a `registry`. Instances derive from this registry class, and are the typical location to store entity data.
```c++
// Typically, instance or a class deriving from it (such as client or server) is used instead.
registry reg;


// Creation and destruction of entities.
auto entt_1 = reg.create_entity();
auto entt_2 = reg.create_entity(transform_component { ... }, motion_component { ... }, mesh_component { ... });

reg.destroy_entity(entt_2); // Components for entt_2 are also destroyed.


// Addition and removal of components.
reg.set_component(entt_1, transform_component { ... });
bool has = reg.has_component<transform_component>(entt_1);
auto& val = reg.get_component<transform_component>(entt_1);
reg.remove_component<transform_component>(entt_1);

if (auto* cmp = reg.try_get_component<transform_component>(entt_1); cmp) {
   my_logger.info(cat("entt_1 is at ", cmp->position, "."));
}


// Addition and removal of systems.
auto my_pipeline = make_shared<gfx::single_pass_pipeline>(...);

auto [id, system] = reg.add_system(system_renderer<
   meta::pack<transform_component> // Uniforms
> { my_pipeline });

reg.remove_system(id);
``` 

## Components
Any class (that is at least movable) can be a component, but typically simple POD types are used. Modifying component data is typically the task of a system, to it usually does not make much sense to add functionality to a component directly. The engine provides implementations for commonly used components like `transform`-, `motion`-, and `mesh`-components, but users may also create their own.

Components may have tags added to them to indicate some specific requirements. This is done by adding a typedef or nested class with the name of the given tag to the component:
```c++
struct my_component {
   using non_synchronizable_tag = void; // This component is never synchronized between client and server.
   using non_removable_tag = void;      // This component cannot be removed from an entity once it has been added.
   using constant_address_tag = void;   // Pointers to this component will remain valid as long as it is part of the same entity.
};
```

Furthermore, components may implement callbacks for when they are added or removed from an entity:
```c++
struct my_component {
   void on_component_added(registry& r, entt::entity e) {
      my_logger.info(cat("I am now part of ", e));
   }

   void on_component_removed(registry& r, entt::entity e) {
      my_logger.info(cat("I am no longer part of ", e));
   }
};
```

Since components are accessed by their type, an entity can have only one instance of a given component associated with it. To overcome this limitation, the engine provides a `named_component` class which can be used to wrap other component types:

```c++
auto entt = reg.create_entity();
reg.set_component(entt, named_component<"countdown",   u32>{ 100 });
reg.set_component(entt, named_component<"cats_stored", u32>{ 0 });
```

## Views
A view is an object that can be used to access all entities and components that have and/or don't have a given set of components. Views can be created from the registry and from `entt::storage` and `entt::sparse_set` objects:

```c++
registry reg;

// View all entities with transform and motion components.
auto v1 = reg.view<transform_component, motion_component>();

// View all entities.
auto v2 = reg.view<>();

// View all entities that have a transform and a motion component, but no invisibility component.
auto v3 = reg.view_pack<
   meta::pack<transform_component, motion_component>,
   meta::pack<invisibility_component>
>();

// View all entities, except those with an invisibility component.
auto v4 = reg.view_pack<meta::pack<>, meta::pack<invisibility_component>>();


// Create views from different kinds of storage objects:
entt::storage<int> my_storage;
entt::sparse_set my_set;

auto v5 = view_from_storage(my_storage);
auto v6 = view_from_set(my_set);


// Different views can be combined into one.
// View all entities with transform and motion components that are also in my_set.
auto v7 = v1 | v6;


// Iterating over views.
for (auto entt : v7) {
   auto& transform = v7.get<transform_component>(entt);
   ...
}

for (auto [entt, transform, motion] : v7.each()) { ... }
v7.each([] (auto entt, auto& transform, auto& motion) { ... });
``` 

## Systems
Systems are classes that implement the `system` CRTP interface. A system class must provide a list of included and excluded components, and optionally an update function which accesses all entities that have these components:

```c++
template <template <typename System> typename... Mixins>
class my_system : public system<
   my_system<Mixins...>, 
   meta::pack<transform_component, motion_component>, // Included components
   meta::pack<immovable_component>,                   // Excluded components
   deduce_component_access,                           // Components accessed by the system (for thread-safety).
   Mixins...
> {
public:
   void on_system_update(registry& owner, view_type view, nanoseconds dt) {
      const float dt_seconds = float(dt.count()) / 1e9f;      

      for (auto entt : view) {
         auto& transform = view.get<transform_component>(entt);
         auto& motion    = view.get<motion_component>(entt);

         transform.position += motion.linear_velocity * dt_seconds;
         transform.rotation = glm::normalize(glm::mix(glm::identity<quatf>(), motion.angular_velocity)) * transform.rotation;
      }
   }
}
```

Additionally, a system may do any of the following:
- Provide a method with signature `static u8 access_mode_for_component<T>(void)` for every T in `AccessedComponents`, returning how a given accessed component is used by the system. Returned value should be one or more `system_access_mode` values, bitwise OR'ed together. If no such function is provided, the engine assumes the system may access the component in any possible way (read / write / add / remove).
- Provide a method with signature `static bool has_unsafe_side_effects(void)`. If this method returns true, the system is assumed to be non-threadsafe, and will always be invoked on the main thread and no other systems will be invoked concurrently to it. The default is to return true.
- Provide a method with signature `u16 get_priority(void) const`, which determines when the system will be updated compared to other systems.
- Provide a method with signature `void on_system_added(registry&)`, which will be invoked when the system is added to a registry.
- Provide a method with signature `void on_system_removed(registry&)`, which will be invoked when the system is removed from a registry.
- Use `create_empty_view` as its list of required components to create an empty view when the system is updated. (Note: setting the required component list to `meta::pack<>` matches ALL entities.)
- Use `deduce_component_access` as its list of accessed components to automatically use all included and excluded components as accessed components (Note: excluded components still count as accessed since they are used to filter the view.).

#### Mixins
A system can have mixins added to it. Each provided mixin becomes a base class of the system, extending its functionality with the contents of the mixin. A mixin should implement the `system_mixin` CRTP-interface and be a template class of the form `template <typename System> class my_mixin { ... }`. The mixin will receive the type of the system it is extending as a template parameter when it is added to a system.  
Note that because mixins are used as base classes of the system they extend, the system is an [incomplete type](https://en.cppreference.com/w/cpp/language/type#Incomplete_type) when it is passed as a template parameter to the mixin. This means the restrictions that C++ imposes on working with incomplete types apply.

```c++
template <typename System> class my_mixin : public system_mixin<
   my_mixin<System>,
   System,
   meta::pack<transform_component> // Accessed components
> { ... };

template <template <typename System> typename... Mixins>
class my_system : public system<...> { ... };


registry reg;
auto [id, system] = reg.add_system(my_system<my_mixin> { ... });
```

The `system_mixin` provides a set of overridable methods similar to that of the system interface (Notably `access_mode_for_component`, `has_unsafe_side_effects` and callbacks for adding, removing and updating the system.), except instead of `on_system_[added|removed|update]` methods, the interface provides `[before|after]_system_[added|removed|update]` methods, which are invoked before and after the methods of the system the mixin belongs to.

## Static Entities
While an Entity Component System offers a lot more flexibility compared to an OO-based approach, one feature it notably lacks is the concept of a class as a template for many identical or nearly-identical entities. The engine resolves this through the addition of so-called static entities: entities that are generated from a class, but still function as a normal entity within the ECS:
```c++
class cat : public static_entity {
public:
   using static_entity::static_entity;

   // Components
   transform_component VE_COMPONENT(transform) = transform_component { ... };
   motion_component VE_COMPONENT(motion) = motion_component { ... };
   mesh_component VE_COMPONENT(mesh) = mesh_component { ... };
   light_component VE_COMPONENT(light_source) = light_component { ... };

   // Component functions
   // Becomes a component of type named_function_component<"update", void, const invocation_context&, nanoseconds>
   // (Note: invocation context parameter is implicitly added and used to resolve the current static_entity instance.)
   void VE_COMPONENT_FN(update)(nanoseconds dt) { ... }
};
```

Static entities can be instantiated and added to the registry. Their address will remain constant after they have been added.  
Note that static entities do not directly store their components, even if it appears they do: components are always stored in the registry.
```c++
auto& c = reg.store_static_entity(cat { &reg });

// Both these methods perform the same action.
auto& light_1 = c.light_source;
auto& light_2 = reg.get_component<light_component>(c.get_id());
```

## Differences with ENTT
For people that are already familliar with the ENTT library, the fork used by the engine makes some changes users should be aware of:
- [ETO](https://github.com/skypjack/entt/wiki/Crash-Course:-entity-component-system#empty-type-optimization) is still applied, but is completely transparent. Methods returning components return references, like they would for any other component, and usage of ETO is automatically disabled for components that are not trivally movable and destructable. 
- As a consequence of the above, ETO is not applied to [non-standard-layout types](https://en.cppreference.com/w/cpp/named_req/StandardLayoutType).
- Exclude-only and include-everything views are supported, as well as views over non-registry objects, like `entt::storage` (Even without its usual mix-ins) and `entt::sparse_set`.
- Two views that contain the same component can be merged, and the resulting view will not contain the component twice. A check is performed to assert that both component pools are actually the same.