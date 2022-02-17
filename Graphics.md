## Project Structure
The engine is made such that it should be easy to switch the underlying graphics API for a different one. To achieve this, graphics functionality is split into two different subfolders: API-dependent parts of the engine can be found in `platform/graphics/api-name`, while the API-independent parts can be found in `./graphics`.  
While the underlying implementation will be different, each implementation in `platform/graphics` exposes the same API, and can be switched for any other implementation without any changes to user code.  
  
## Pipelines
The VoxelEngine graphics-API is based around pipelines. To perform a rendering operation, a `pipeline` renders one or more `vertex_buffers` to a `render_target`. A render target may represent a window, but can also be used to render to a texture.  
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
}
```