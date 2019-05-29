`CBufferVk::CBufferVk` queues the buffer copy after whatever is in the queue already. This is incorrect when the user expects the copy to happen before the draw calls.

Primitive restart is always disabled.