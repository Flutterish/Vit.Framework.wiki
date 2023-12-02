2D rendering is done using draw nodes - packets of data uploaded from the update thread to the render thread.

# Triple buffer
Data synchronisation is done using a triple buffer - this means there are 3 copies of each draw node. This approach allows zero sync time between the 2 threads. The render thread reads from one buffer, and the update thread alternates between uploading to the 2 remaining ones. When the render thread is done, it reads from the most recent buffer, and the update thread can now write to the released buffer.

# Larger data uploads
Of course we wouldn't want things like baked meshes to be stored thrice. For such cases we use shared data, which is usually stored on the containing drawable or a shared data class passed to all 3 draw nodes. This shared data is treated as render-thread only. The data needed to construct the larger upload still needs to be stored on each draw node. You can use the `RenderThreadScheduler` if you wish to create one-time uploads.

# Batch contracts
Draw nodes are flattened to a `DrawNodeCollection`, which is later "compiled". This basically allows for higher-level batching. The nodes are grouped by the "batch contract", which then renders compatible nodes together, or in an optimised manner. If no batch contract is present, the draw node's `Draw` method is called instead.