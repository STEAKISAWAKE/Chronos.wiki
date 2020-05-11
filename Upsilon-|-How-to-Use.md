Welcome to Upsilon!

Here are some basics to get you started.

## Your first window
Lets not get into any confusing game logic just yet. We're going to start with creating a basic renderer.

```c++
#include "Render/Render.h"

int main()
{
    Render render(E_VulkanRHI)
}
```
What we just did here was create a Vulkan renderer! That's it, its that easy.
By the time the game engine is finished there will probably be many more render types.
##  
Next lets create a shader to create a simple square!

Vertex Shader
```glsl
#version 450
#extension GL_ARB_separate_shader_objects : enable

layout(binding = 0) uniform CameraUniformBuffer
{
    mat4 model;
    mat4 view;
    mat4 projection;
} cub;

layout(location = 0) in vec2 inPosition;
layout(location = 1) in vec3 inColor;

layout(location = 0) out vec3 fragColor;

void main() 
{
    gl_Position = cub.projection * cub.view * cub.model * vec4(inPosition, 0.0, 1.0);
    fragColor = inColor;
}
```

Fragment Shader
```glsl
#version 450
#extension GL_ARB_separate_shader_objects : enable

layout(location = 0) in vec3 fragColor;

layout(location = 0) out vec4 outColor;

void main() {
    outColor = vec4(fragColor, 1.0);
}
```
(Dont forget to compile these using glslc!)
Soon you will not have to create such basic shaders and they will be done and compiled when you download!
##   
Now we can create out render meshes!


