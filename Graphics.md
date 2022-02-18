## Project Structure
The engine is made such that it should be easy to switch the underlying graphics API for a different one. To achieve this, graphics functionality is split into two different subfolders: API-dependent parts of the engine can be found in `platform/graphics/api-name`, while the API-independent parts can be found in `./graphics`.  
While the underlying implementation will be different, each implementation in `platform/graphics` exposes the same API, and can be switched for any other implementation without any changes to user code.  
  
## Overview
The VoxelEngine graphics-API is based around pipelines. To perform a rendering operation, a `pipeline` renders one or more `vertex_buffers` to a `render_target`, possibly using some `uniforms`. A render target may represent a window, but can also be used to render to a texture.  
The ECS contains the `system_renderer`, which contains such a pipeline and uses it to render the `mesh_component` of any entity matched by it.  
A minimal renderer setup could look something like this:  
```c++
void game::post_init(void) {
   using vertex_t = gfx::vertex_types::texture_vertex_3d;

   game::window   = gfx::window::create(gfx::window::arguments { .title = "My Game" });
   game::texmgr   = make_shared<gfx::texture_manager<>>();
   game::camera   = gfx::perspective_camera { };
   game::pipeline = make_shared<gfx::single_pass_pipeline>(
      game::window->get_canvas(), 
      gfx::shader_cache::instance().get_or_load_shader<vertex_t>("simple")
   );

   pipeline->set_uniform_producer(&game::camera);
   pipeline->set_uniform_producer(game::texmgr->get_atlas());

   auto [ecs_system_id, ecs_system] = game::client->add_system(system_renderer<
      meta::pack<transform_component>,
      meta::pack<my_render_tag>
   > { pipeline }) ;

   auto entt = game::client->create_entity(
      my_render_tag { },
      transform_component { },
      mesh_component { make_shared<gfx::unindexed_vertex_buffer<vertex_t>>(create_mesh()) }
   );
}
```

## Vertex Buffers
Vertex buffers (VBOs) contain the geometry of objects rendered in the world. The engine supports both indexed and unindexed VBOs, as well as compound VBOs, which can be used to contain a set of other buffers, and render them as if they were a single one:
```c++
using vertex_t = gfx::vertex_types::color_vertex_3d;
using index_t  = u32;

unindexed_mesh<vertex_t> u_mesh {
   .vertices = { vertex_t { ... }, vertex_t { ... }, ... }
};

auto u_buffer = make_shared<gfx::unindexed_vertex_buffer<vertex_t>>(std::move(u_mesh));


indexed_mesh<vertex_t, index_t> i_mesh {
   .vertices = { vertex_t { ... }, vertex_t { ... }, ... },
   .indices  = { u32 { ... }, u32 { ... }, ... }
};

auto i_buffer_1 = make_shared<gfx::indexed_vertex_buffer<vertex_t, index_t>>(i_mesh);
auto i_buffer_2 = make_shared<gfx::indexed_vertex_buffer<vertex_t, index_t>>(i_mesh);


// Note: compound buffer stores sub-buffers that share vertex and index types.
auto compound_buffer = make_shared<gfx::compound_vertex_buffer<vertex_t, index_t>>();
compound_buffer->insert(std::move(i_buffer_1));
compound_buffer->insert(std::move(i_buffer_2));
```

Vertex buffers can be wrapped in a `mesh_component` and used within the ECS to render entities with the `system_renderer`.
```c++
game::client->add_component(my_entity, mesh_component { std::move(compound_buffer) });
``` 