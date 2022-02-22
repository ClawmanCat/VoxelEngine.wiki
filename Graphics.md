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

   auto vbo = gfx::unindexed_vertex_buffer<vertex_t>::create();
   vbo->store_mesh(...);

   auto entt = game::client->create_entity(
      my_render_tag { },
      transform_component { },
      mesh_component { vbo }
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

auto u_buffer = gfx::unindexed_vertex_buffer<vertex_t>::create();
u_buffer->store_mesh(u_mesh);


indexed_mesh<vertex_t, index_t> i_mesh {
   .vertices = { vertex_t { ... }, vertex_t { ... }, ... },
   .indices  = { u32 { ... }, u32 { ... }, ... }
};


auto i_buffer_1 = gfx::indexed_vertex_buffer<vertex_t, index_t>::create();
i_buffer_1->store_mesh(i_mesh);

auto i_buffer_2 = gfx::indexed_vertex_buffer<vertex_t, index_t>::create();
i_buffer_2->store_mesh(i_mesh);

// Note: compound buffer stores sub-buffers that share vertex and index types.
auto compound_buffer = make_shared<gfx::compound_vertex_buffer<vertex_t, index_t>>();
compound_buffer->insert(std::move(i_buffer_1));
compound_buffer->insert(std::move(i_buffer_2));
```

Vertex buffers can be wrapped in a `mesh_component` and used within the ECS to render entities with the `system_renderer`.
```c++
game::client->add_component(my_entity, mesh_component { std::move(compound_buffer) });
``` 
  
Note that the type of the vertex used within each buffer is checked against the inputs of the shader when it is used. If the shader expects a different kind of vertex than the one provided, an assert will be triggered.


## Uniforms
Uniforms are values that remain constant during the rendering of multiple vertices, like the transform of the rendered entity, the position of the camera and the lighting of the scene. Uniforms can be set on both at the buffer as well as at the pipeline level.
When both the pipeline and the buffer provide a value for a uniform, a `combine_function` is used to combine the two values.

```c++
shared<gfx::pipeline> pipeline = get_pipeline();
shared<gfx::vertex_buffer> vbo = get_vbo();

// Shader will use pipeline_transform * vbo_transform when rendering.
// Note: when no combine function is provided, the VBO value overrides the pipeline value.
pipeline.set_uniform_value<mat4f>("transform", mat4f { ... });
vbo.set_uniform_value<mat4f>("transform", mat4f { ... }, combine_functions::multiply);
```

The following objects can be used as uniforms:
- Any scalar or tensor object that has a corresponding GLSL type (ints, floats, vectors, matrices, etc.) and arrays or structs containing said objects.
- Any object that implements the `uniform_convertible` CRTP interface (typically ECS components).
- Pointers to objects implementing the `uniform_convertible` CRTP interface, given that they remain valid while they are used.
- Any object that implements the `uniform_sampler` interface (typically texture atlases).
- Any callable object that produces a valid uniform value when invoked.
- Any object that derives from the `uniform` class (Typically only used internally).
  
Note that the type of each uniform is checked against the inputs of the shader when it is used. If the shader expects a different kind of uniform than the one provided, an assert will be triggered.  
  
When using the `system_renderer`, a list of components can be provided that are directly used as uniforms. For example it is possible to automatically use the transform component of each entity as the transform used while rendering it. Components used in this way must implement the `uniform_convertible` CRTP interface:
```c++
auto [ecs_system_id, ecs_system] = game::client->add_system(system_renderer<
   meta::pack<transform_component>,   // Use entity transform as uniform.
   meta::pack<my_render_tag>          // Only render entities with a render tag.
> { pipeline }) ;

// Entity will be rendered at position [10, 10, 10].
auto entt = game::client->create_entity(
   my_render_tag { },
   transform_component { .position = vec3f { 10, 10, 10 } },
   mesh_component { make_shared<gfx::unindexed_vertex_buffer<vertex_t>>(create_mesh()) }
);
```

## Textures
Textures in the engine are typically managed through texture atlases. The engine provides two atlas types by default, but also supports user-provided atlas classes (Through implementing the `texture_atlas` CRTP interface).
  
- The `aligned_texture_atlas` splits a texture into blocks of a provided size, that can be marked as occupied or free. This class is especially useful if your textures all share a common size, or a multiple thereof.
- The `generative_texture_atlas` wraps another atlas type, and automatically generates new atlas instances when existing instances become full. 
  
The `texture_manager` wraps such an atlas class and provides texture caching and name-based lookup. This is the class you will typically use when you actually need to load textures. The `texture_manager` supports loading textures from different sources, such as files, texture-generating functions and by providing a texture directly.

```c++
gfx::texture_manager<> texmgr {};
std::vector<gfx::subtexture> textures;


// Texture loading using a texture_source:
gfx::file_image_source file_tex_src { my_texture_dir / "texture.png", &gfx::missing_texture::color_texture /* <- Fallback texture */ };
gfx::generative_image_source gen_tex_src { "autogenerated_texture", [&] { ... } };

image_rgba8 my_image = ...;
gfx::direct_image_source img_tex_src { "my_image", &my_image };

textures.push_back(texmgr.get_or_load(file_tex_src));
textures.push_back(texmgr.get_or_load(gen_tex_src));
textures.push_back(texmgr.get_or_load(img_tex_src));


// Texture loading using a simplified wrapping function. These perform the same function as their texture_source counterparts.
textures.push_back(texmgr.get_or_load(my_texture_dir / "texture.png", gfx::missing_texture::color_texture));
textures.push_back(texmgr.get_or_load("autogenerated_texture", [&] { ... }));
textures.push_back(texmgr.get_or_load("my_image", my_image));
```

Any texture atlas can be used directly as an uniform source. The uniform will appear in the shader as an array of samplers of size `VE_MAX_FS_SAMPLERS`, with the same name as that of the atlas. Note that although this array size is constant, only the first *n* elements are initialized, where *n* is the number of textures in the atlas.
Typically, vertices will store the index of the texture they use, along with the uv-coordinates, and use this to index into this array in the shader.

```c++
auto pipeline = make_shared<gfx::single_pass_pipeline>(...);
pipeline->set_uniform_producer(texmgr.get_atlas());

auto tex = texmgr.get_or_load(...);

// Create a quad. (Note: in practice you can use the gfx::textured_quad method for this.)
constexpr std::array uv_deltas { vec2f { 0, 1 }, vec2f { 0, 0 }, vec2f { 1, 1 }, vec2f { 1, 0 } };

gfx::unindexed_textured_mesh mesh {
   .vertices = {
      gfx::texture_vertex_3d { .position = ..., .uv = tex.uv + uv_deltas[0], .texture_index = tex.binding },
      gfx::texture_vertex_3d { .position = ..., .uv = tex.uv + uv_deltas[1], .texture_index = tex.binding },
      gfx::texture_vertex_3d { .position = ..., .uv = tex.uv + uv_deltas[2], .texture_index = tex.binding },
      gfx::texture_vertex_3d { .position = ..., .uv = tex.uv + uv_deltas[3], .texture_index = tex.binding },
   }
};

auto vbo = gfx::unindexed_vertex_buffer<gfx::texture_vertex_3d>::create();
vbo->store_mesh(mesh);

gfx::draw_data dd { .buffers = { vbo.get() }, ... };
pipeline->draw(dd);
```

```glsl
uniform sampler2D textures[VE_MAX_FS_SAMPLERS];

in vec2 uv;
in flat uint texture_index;

out vec4 color;

void main() {
   color = texture(textures[texture_index], uv);
}
```

## Shaders
TODO

#### GLSL Extensions
TODO

## Rendering Pipelines
TODO

#### Simple Pipeline
TODO

#### PBR Pipeline
TODO