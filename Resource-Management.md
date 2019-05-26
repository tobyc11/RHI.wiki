# Resource Management
Resources can be divided into two major types: buffer and image. Images are more complicated since the GPU does format magic under the hood, but the memory allocation and update strategies are similar.

## Buffer
You must supply RHI with how you are going to use the buffer upon creation. The usage flags consist of two aspects: the pipeline binding points, and the update pattern.
```cpp
enum class EBufferUsageFlags
{
    Index,
    Vertex,
    IndirectDraw,
    Uniform,
    Storage,
    UniformTexel,
    StorageTexel,

    Default,
    Dynamic,
    Staging
};
```

## Image