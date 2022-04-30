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
The engine supports shaders written in GLSL, with some optional [extra functionality](https://github.com/ClawmanCat/VoxelEngine/wiki/Graphics#glsl-extensions). Each shader consists of one or more stages. What kind of stages a shader consists of depends on the shader type. Shaders are managed through the `shader_cache`, which automatically loads, caches and reflects over shaders as they are needed:
```c++
// Finds all shaders in the shader folder matching the given name (SHADER_DIR/my_shader.vert.glsl, SHADER_DIR/my_shader.frag.glsl, etc.).
auto shader_from_name = gfx::shader_cache::instance().get_or_load_shader("my_shader");

// Equivalent to above, but uses the given directory instead of the default shader directory.
fs::path my_dir = ...;
auto shader_from_dir = gfx::shader_cache::instance().get_or_load_shader(my_dir, "my_shader");

// Loads each shader stage from a file in the list and combines them into a single shader with the given name.
std::vector<fs::path> my_shader_stages { ... };
auto shader_from_list = gfx::shader_cache::instance().get_or_load_shader(my_shader_stages, "my_shader");

// Once the shader has been loaded once, it can be retrieved again using just the name.
auto shader_from_cache = gfx::shader_cache::instance().get_shader("my_shader");
```
Internally, the engine uses the `shader_compiler` class to perform shader compilation. This class can also be used directly if shader caching is not desired. Along with the shader object itself, reflection data is generated, which can be obtained by calling `shader.get_reflection()`.  
It is possible to provide settings like preprocessor definitions when compiling shaders using the shader cache using the `settings` parameter. The shader cache may contains multiple instances of the same shader, compiled with different settings.  
  
The engine is built so that different shader pipeline types (Compute, Ray-tracing, etc.) can be added later, and thus have an associated pipeline type. The pipeline type is deduced from the file extensions of the shader stage files. Currently, the engine only supports rasterization pipelines:

**Rasterization Pipeline**  
The rasterization pipeline is the typically used pipeline for rendering. Shaders of this type must provide at least a vertex and a fragment stage. The vertex stage can be a vertex shader (`.vert.glsl`) or a G-Buffer input shader (`.g_input.glsl`). The difference between these two is purely semantic: the G-Buffer input shader is typically used to indicate that the shader generates a screen-filling quad, and thus has no vertex buffer inputs.

| Stage | Type | Required |
| :---: | ---- | :------: |
| Vertex | Either: <br /> `.vert.glsl` (Vertex Shader) <br /> `.g_input.glsl` (G-Buffer Input Shader) | Yes |
| Tesselation Control | `.tctrl.glsl` (Tesselation Control Shader) | No |
| Tesselation Evaluation | `.teval.glsl` (Tesselation Evaluation Shader) | No |
| Geometry | `.geo.glsl` (Geometry Shader) | No |
| Fragment | `.frag.glsl` (Fragment Shader) | Yes |

#### Recompilation & Respecialization
Shaders can be dynamically recompiled and respecialized after they are created by simply calling `shader.recompile(gfx::shader_compile_settings { ... })` or `shader.respecialze(gfx::shader_specialize_settings { ... })`. 
For both of these methods, a `*_with_cache`-version also exists, which automatically fetches the shader with the new settings from the cache if it exists, and stores the newly created shader in the cache if it does not find it there already.
```c++
shared<gfx::shader> my_shader = gfx::shader_cache::instance().get_or_load(...);
gfx::shader_compile_settings compile_settings = gfx::shader_cache::instance().get_default_compile_options();
gfx::shader_specialize_settings spec_settings = compile_settings.specialization_settings;

// Change specialization constant 'x' to 11.
spec_settings.template set_constant<u32>("x", 11);
auto respecialized = my_shader.respecialize_with_cache(spec_settings); // Uses same cache used to create original shader.

// Change preprocessor definition 'y' to 1.
compile_settings.compiler_options.AddMacroDefinition("y", "1");
auto recompiled = my_shader.recompile_with_cache(compile_settings);
```

#### GLSL Extensions
Unlike normal GLSL shaders, the engine allows the usage of `#include` to include other shader files (Typically with the extension `.util.glsl` although this is not enforced). The `#pragma once` directive is also available to aid with this.  
Furthermore, the engine defines several preprocessor macros that can be used within each shader:
| Name | Value |
| --- | --- |
| `VE_GRAPHICS_API` | A lowercase string containing the name of the graphics API, e.g. `opengl`. |
| `VE_MAX_VS_SAMPLERS` | The number of samplers that can be bound in a vertex shader. |
| `VE_MAX_FS_SAMPLERS` | The number of samplers that can be bound in a fragment shader. <br /> This is the size of the array of samplers that is provided as an uniform when using a texture atlas with `set_uniform_producer`. |
| `VE_MAX_SAMPLERS` | The number of samplers that can be bound in total. |
| `VE_MAX_UBO_SIZE` | The maximal size in bytes of an Uniform Buffer Object (UBO). |

The engine supports three new GLSL keywords: `UBO`, `SSBO` and `CONSTANT` which can be used to declare Uniform Buffers, Shader Storage Buffers and Specialization Constants respectively. The layout and binding are set automatically when these keywords are used. The engine assures bindings correctly match between different stages of the shader.
```glsl
UBO MyUBO { uint x; uint y; uint z; };
SSBO MySSBO { float variable_length[]; };
CONSTANT uint MyConstant = 34;
```

#### Preprocessor
The aforementioned changes from standard GLSL are achieved by a custom preprocessor which is invoked before shader source code is passed to the GLSL compiler. By default, the engine uses the [Boost.Wave](https://www.boost.org/doc/libs/1_78_0/libs/wave/index.html) preprocessor to perform preprocessing operations. It is possible to interact with this preprocessor directly to change the way in which shaders are parsed:
```c++
auto& compiler = gfx::shader_cache::instance().get_compiler();
auto wave_preprocessor = compiler.get_preprocessor("ve.preprocessor"); // Default preprocessor

wave_preprocessor->add_include_path(MY_SHADER_DIR);
wave_preprocessor->add_macro("MY_CONSTANT=11");
wave_preprocessor->add_macro("MY_FN(X)=3*X+4 - (X * X)")

// Add a custom action to modify the Boost.Wave context directly before it is used.
using wave_context = typename gfx::preprocessors::wave_preprocessor<>::wave_context;
wave_preprocessor->add_context_action([] (wave_context& wave_ctx, std::string& shader_src, arbitrary_storage& ve_ctx) { ... });
```
Furthermore, it is also possible to add new preprocessors to the compiler:
```c++
struct my_preprocessor : gfx::preprocessors::shader_preprocessor {
   explicit my_preprocessor(std::string name, u16 priority = priority::NORMAL)
      : shader_preprocessor(std::move(name), priority)
   {}

   // Modify shader source in some way.
   void operator()(std::string& src, arbitrary_storage& context) const override { ... }
};

compiler.add_preprocessor(make_shared<my_preprocessor>("my_preprocessor"));
```
Preprocessors are invoked based on their priority. It is possible to pass data between different preprocessors by storing it in the context object.  
By default, the context object already contains the name of the shader (`std::string ve.filename`), the full filepath (`fs::path ve.filepath`), the current shader stage (`const gfx::shader_stage* ve.shader_stage`), the current compiler options (`const shaderc::CompileOptions* ve.compile_options`) and a list of all previously invoked preprocessors (`std::vector<std::string> ve.completed_stages`).  
  
To extend the functionality of the preprocessor further, the [Boost.Preprocessor](https://www.boost.org/doc/libs/1_78_0/libs/preprocessor/doc/index.html) library is made available for use within shaders as well. It can be included with `#include "boost/preprocessor.hpp"` (The fact that it is a C++ header does not matter: it only contains preprocessor macros, and no actual C++ code), and can be used as one would in C or C++:
```glsl
#version 430
#include "boost/preprocessor.hpp"

#define REPEAT_CONTENT(Z, N, D) SomeFn(N);

void main() {
   // Expands to SomeFn(0); SomeFn(1); ... etc.
   BOOST_PP_REPEAT(10, REPEAT_CONTENT, _);
}
```

## Rendering Pipelines
Users can create their own rendering pipelines by extending the pipeline class, but the engine also provides some built-in pipelines that can be used directly:

#### Single Pass Pipeline
The use of the `single_pass_pipeline` is twofold: it both serves as the simplest possible rendering pipeline, accepting a shader and then simply performing a rendering operation using that shader as well as being usable as a building block for more complex shader pipelines:
```c++
// Creating a simple rendering pipeline:
using vertex_t = gfx::vertex_types::texture_vertex_3d;

auto pipeline = make_shared<gfx::single_pass_pipeline>(
   /* Render Target: */ window->get_canvas(), 
   /* Shader:        */ gfx::shader_cache::instance().get_or_load_shader<vertex_t>("simple")
);
```

```c++
// Creating a multi-pass pipeline from single pass pipeline subpasses:
class my_pipeline : public gfx::pipeline {
public:
   explicit my_pipeline(shared<render_target> target) 
      : pipeline(&gfx::pipeline_category::RASTERIZATION, std::move(target)) 
   {
      setup_passes();
   }

   void draw(const draw_data& data) override {
      if (!get_target()->requires_rendering_this_frame()) return;

      // Push current pipeline and its uniforms to draw state.
      raii_tasks on_destruct;

      data.ctx->pipelines.push(this);
      on_destruct.add_task([&] { data.ctx->pipelines.pop(); });
      data.ctx->uniform_state.push_uniforms(this);  
      on_destruct.add_task([&] { data.ctx->uniform_state.pop_uniforms(); });

      // Typically, only internal render targets (i.e. not the final one provided in the constructor) are cleared.
      // This allows multiple pipelines to draw to the same final target, without one destroying the result of the other.
      // Note that window canvas render targets get cleared automatically anyway after each frame is shown.
      geometry_pass->get_target()->clear();

      // Use a screen filling quad as the input for lighting pass.
      draw_data quad_data = draw_data_to_g_input(data);
      geometry_pass->draw(data);
      lighting_pass->draw(quad_data);
   }
private:
   shared<gfx::single_pass_pipeline> geometry_pass, lighting_pass;

   void setup_passes(void) {
      // When we create a multi-pass pipeline, we usually want to create a render target for each subpass,
      // and then bind the outputs of each subpass to the inputs of the next one.
      // The engine provides a method to easily perform such chaining. For the actual implementation, see
      // VoxelEngine/platform/graphics/<API>/pipeline/pipeline_builder.hpp.
      auto geometry_pass_shader = ...;
      auto lighting_pass_shader = ...;

      auto geometry_pass_def = gfx::renderpass_definition { geometry_pass_shader };
      geometry_pass_def.add_depth_attachment("depth");
      geometry_pass_def.add_color_attachments({ "color", "position", "normal", "material" });

      // Note: name transform indicates how the name of the attachment is transformed to get the name of the uniform in the next stage.
      // e.g. geometry pass color attachment will map to uniform g_color in lighting pass.
      // Note: last subpass has no attachments, since its target will be the final target of the pipeline.
      auto lighting_pass_def = gfx::renderpass_definition { lighting_pass_shader, gfx::name_transforms::add_prefix { "g_" } };

      move_into(
         build_pipeline({ std::move(geometry_pass_def), std::move(lighting_pass_def) }, get_target()),
         geometry_pass, lighting_pass
      );
   }
};
```

#### PBR Pipeline
The engine offers the `pbr_pipeline` class for performing deferred physically based rendering. The usage of this pipeline is identical to that of the `single_pass_pipeline`, except its vertex type is hardcoded to be `material_vertex_3d` and uniforms must be provided for lighting and bloom data.  
This can be achieved by adding the associated mixins to the renderer managing the pipeline.

## Mixins
As with other systems, the functionality of `system_renderer` can be extended with mixins. The engine currently provides the following mixins that can be added to renderer systems (Found in `VoxelEngine/ecs/systems/system_renderer_mixins.hpp`):

#### Lighting Mixin
The lighting mixin extracts lighting data from entities with a `light_source` component, and makes them available to the rendering pipeline.
The lighting mixin is templatized with lists of included and excluded components. These can be used to select what entities will be used as light sources when rendering. To match the expected format for the system's mixin template-template-parameter, the helper template `lighting_mixin_for<Included, Excluded>::template type` can be used.

#### Bloom Mixin
The lighting mixin manages the settings required for performing the bloom effect and makes them available to the rendering pipeline. 