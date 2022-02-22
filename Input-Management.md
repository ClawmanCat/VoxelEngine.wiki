## Input Manager
User input in the engine is managed by the `input_manager` class. The `input_manager` is an `event_dispatcher` that can be subscribed to to listen for input events:

```c++
input_manager::instance().add_handler([] (const key_down_event& e) {
   my_logger.info(cat("Key ", SDL_GetKeyName(e.new_state.key), " was pressed."));
});

input_manager::instance().add_handler([] (const mouse_move_end_event& e) {
   const auto delta = e.end_state.position - e.begin_state.position;
   my_logger.info(cat("Mouse moved by ", delta, " distance."));
});

input_manager::instance().add_handler([] (const window_hidden_event& e) {
   my_logger.info("Where did it go?");
});
```
A complete list of events dispatched by the `input_manager` can be found in `VoxelEngine/input/keyboard.hpp`, `VoxelEngine/input/mouse.hpp` and `VoxelEngine/input/window.hpp`.

## Input Binder
Typically, it is not desirable to listen for input events directly. Instead, it is usually desirable to create a named list of bindings, which can be bound to any input, and then listened for by name. To accomplish this, the engine provides the `input_binder` class:

```c++
input_binder controls;

// Set up controls to use WASD.
controls.create_alias("move_forwards",  keyboard_input { SDLK_w });
controls.create_alias("move_backwards", keyboard_input { SDLK_s });
controls.create_alias("move_left",      keyboard_input { SDLK_a });
controls.create_alias("move_right",     keyboard_input { SDLK_d });

constexpr std::array motions {
   std::pair { "move_forwards",  direction::FORWARD  },
   std::pair { "move_backwards", direction::BACKWARD },
   std::pair { "move_left",      direction::LEFT     },
   std::pair { "move_right",     direction::RIGHT    }
};

for (const auto& [name, direction] : motions) {
   controls.add_binding(name, [direction = direction] { player.move(direction); });
}

// Change controls to use arrow keys instead.
controls.create_alias("move_forwards",  keyboard_input { SDLK_UP    });
controls.create_alias("move_backwards", keyboard_input { SDLK_DOWN  });
controls.create_alias("move_left",      keyboard_input { SDLK_LEFT  });
controls.create_alias("move_right",     keyboard_input { SDLK_RIGHT });
```

Because the `input_binder` allows any kind of action to be bound to any kind of input event, the underlying input event type may differ and is thus not typically accessed directly (Although bindings may accept a `const void*` to the event and a `std::size_t` representing its type hash).  
Sometimes, it is desirable to limit what kind of inputs can be bound to what kind of handlers. For example, when binding camera controls, we typically want some input event that at least contains some form of distance vector we can use to rotate the camera.  
The `input_binder` allows specifying one or more event types that the handler may be called with, but a callback must be provided for when the provided input does not match any of these event types in this case:
```c++
controls.create_alias("look_around", mouse_motion_input { });

controls.add_specialized_binding<input_categories::motion_progress_events_2d>(
   "look_around",
   [] (const auto& e) {
      auto delta = get_most_recent_state(e).position - get_previous_state(e).position;
      player.rotate_camera(delta);
   },
   binding_error_handlers::warn
);

// Incompatible input. Warning will be generated when key is pressed (binding_error_handlers::warn).
controls.create_alias("look_around", keyboard_input { SDLK_x });

// Compatible input. This will work.
controls.create_alias("look_around", mouse_drag_input { mouse_button::LEFT });
```

A complete list of input types that can be used as alias can be found in `VoxelEngine/input/binder/bindable_input.hpp`.

## Extensibility
Both the `input_manager` as well as the `input_binder` can be extended by the user to support new input types.
For the `input_manager`, `add_custom_handler` can be used to handle SDL events directly, and `dispatch_event` can be used to dispatch new event types.
For the `input_binder`, a class simply needs to extend `input` in order to be used as an alias.