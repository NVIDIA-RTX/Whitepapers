# Into the Woods: Bringing Animated Forests to Real-Time Path Tracing

<small>Dec 17, 2026<br>By Dietger van Antwerpen\*, Edd Biddulph\*, Pascal Gautron\*, Christoph Kubisch, Jan Schmid, Martin Stich, and Magnus Andersson<br>\*Alphabetical order, equal contributions</small>

Woodlands stretching to the horizon, twigs and branches swaying in the wind, brought to life with path-traced lighting. NVIDIA's open-source forest ray tracing tech demo delivers a breakthrough in scale: 60 million independently wind-animated plants across 25 km². The forest renders at over 60 frames per second on a GeForce RTX 4090. The demo automatically and seamlessly reduces geometric and animation detail with distance while preserving the forest’s appearance. Scene assets and acceleration structures fit in just 6 GB of video memory. Rendering runs at 2560×1440, with DLSS Ray Reconstruction producing 3840×2160 output (Figure 1).

All this is made possible by the latest ray tracing APIs: opacity micromaps and NVIDIA RTX Mega Geometry. Cluster acceleration structures (CLAS) share geometry across plant levels of detail, allowing animation to simplify with distance while preserving geometric detail. Opacity micromaps further capture fine foliage detail that would otherwise require many more triangles. Together, geometry reuse and micromaps reduce total level of detail (LOD) asset, instance and acceleration structure memory by 8×. 
Each frame, the terrain is adaptively tessellated, displaced and efficiently instantiated using cluster templates. The Partitioned Top-Level Acceleration Structure (PTLAS) allows partial scene updates, continuously rebuilding only those partitions noticeably affected by plant motion, reducing total frame time by 25%.

The demo is available in two open-source implementations. [vk\_forest\_ray\_tracing](https://github.com/nvpro-samples/vk_forest_ray_tracing) uses NVIDIA's Vulkan extensions for cluster and partitioned acceleration structures. [dx12\_forest\_ray\_tracing](https://github.com/nvpro-samples/dx12_forest_ray_tracing) uses the [equivalent cross-vendor DXR APIs, currently in preview](https://devblogs.microsoft.com/directx/clas-ptlas-preview/). This post gives a broad overview of the application. For more background on the foliage level of detail algorithms and adaptive terrain tessellation, see [Real-time Path Tracing of Massive Dynamic Foliage](https://dl.acm.org/doi/10.1145/3820021) and [vk_tessellated_clusters](https://github.com/nvpro-samples/vk_tessellated_clusters).

<img src="generated/forest_scene.png" alt="Path-traced forest scene" width="900">

*Figure 1\. The 25 km² test scene holds 60 million plants, instantiated from 29 unique models, each with independent wind animation. Path tracing runs at 2560×1440, DLSS Ray Reconstruction outputs 3840×2160.*

## Why this is hard

A realistic forest combines enormous geometric detail with continuous simulation-driven motion. A single tree can contain millions of triangles and appear thousands of times throughout the world, each copy animated differently. Together, this scale and motion pose several challenges for real-time ray tracing:

**Independent deformation requires separate storage.** Rasterization uses vertex shaders to deform shared geometry as each tree is drawn, without storing every deformed copy simultaneously in memory. Ray tracing has no vertex shader stage: all deformed geometry and its acceleration structures must be available before tracing begins. Across millions of trees, this quickly exhausts memory, even with simplified geometry at a distance.

**Rigid animation can require billions of instances.** Ray tracing supports sharing geometry between instances with different translation and orientation. Splitting plants into independently moving rigid parts approximates bending motion while preserving that geometry sharing. But at full detail, our 60 million plants would require around 16 billion instances—too many to store and animate practically.

**Large instance counts make scene updates expensive.** Updating a conventional top-level acceleration structure (TLAS) processes the full structure, even if only one instance changes. Distant plants can stop animating when their motion becomes imperceptible, but their instances still contribute to that work. TLAS maintenance can therefore consume a large share of frame time even when little of the forest visibly changes.

**Merging instances brings geometry duplication back.** Combining distant plant parts reduces instance count, but flattens shared twigs into stored copies. Simplification can reduce that memory cost, yet foliage’s appearance depends on countless fine leaves, needles and twigs. Classic automatic simplification often removes these features too aggressively, making plants look sparse or changing their shape. Alternative representations such as voxel bricks are too slow for ray tracing, lacking native hardware acceleration.

**Ray tracing lacks direct shader support for adaptive terrain.** Rasterization can tessellate and displace terrain on the fly through its shader stages, concentrating detail where needed. Ray tracing has no equivalent stages during traversal: the resulting geometry must already be available in acceleration structures. Adaptive terrain therefore needs a separate path for generating geometry and constructing acceleration structures before tracing begins.

## What the demo does

The demo addresses these challenges by implementing the techniques described in the High-Performance Graphics 2026 paper [*Real-time Path Tracing of Massive Dynamic Foliage*](https://dl.acm.org/doi/10.1145/3820021). The approach combines opacity micromaps with NVIDIA RTX Mega Geometry. Together, these APIs let it preserve foliage appearance with distance while reducing memory requirements and per-frame work. Three principles guide the approach:

* Use on-screen error limits to control simplification.
* Concentrate updates where motion or detail changes matter.
* Aggressively reuse geometry.

Figure 2 gives an overview of how the demo adapts plant detail, terrain tessellation and scene updates around the camera.

![Animated forest distance overview](generated/forest_distance_overview_animated.svg)

*Figure 2\. Plant detail and motion adapt with distance, with shared OMMs and clusters keeping memory manageable. Distant vegetation becomes aggregate geometry or terrain stamps; the top view shows adaptive terrain and selectively rebuilt plant partitions.*

The five numbered parts show how the demo puts the ray tracing APIs to use:

**1\. Plant Level of Detail.** The demo automatically merges independently moving plant parts into larger motion groups with distance, reducing the number of instances to store and animate. It chooses level of detail (LOD) transitions using estimates of on-screen geometry and motion error. To keep merged geometry compact, it selectively replaces fine detail with proxy triangles carrying opacity micromaps (OMMs). These masks preserve the appearance of dense leaves and needles without storing all the original triangles, and ray tracing hardware resolves their opacity efficiently during traversal.

**2\. Reuse.** The demo reuses OMM data wherever the same twig appears within a tree, across its LODs and between different models of the same species. It uses cluster acceleration structures (CLAS) to share geometry between intermediate LODs. Each group of parts that moves together uses one bottom-level acceleration structure (BLAS) and one ray tracing instance. The BLAS references the prebuilt clusters for that group. As groups merge, the same clusters are recombined into fewer BLASes and fewer ray tracing instances. Animation becomes simpler without further reducing geometric complexity or storing another copy of the geometry.

**3\. Aggregation and Stamping.** For the far field, the demo uses OMMs to approximate each larger plant with just three masked triangles. Beyond the animation cutoff, where motion becomes imperceptible, these whole-plant proxies are baked together into aggregate BLASes, so a group needs only one ray tracing instance. Low ground vegetation is instead stamped into the terrain's height and shading, removing its individual instances altogether. Both representations coexist in the far field.

**4\. Adaptive Terrain.** The demo uses cluster acceleration structure templates to efficiently build detailed terrain within its memory and construction budgets. Each frame, the terrain is adaptively tiled and tessellated according to camera distance and the shape of the displaced surface: nearby tiles use finely tessellated triangles, while farther tiles use coarse, tessellated quads. The demo instantiates these prebuilt cluster templates with newly generated, displaced vertex positions, then assembles the resulting clusters into terrain BLASes.

**5\. Selective Rebuilding.** The demo uses a partitioned top-level acceleration structure (PTLAS) to limit rebuilding to changing regions. Plants are assigned to partitions using a quadtree, with smaller partitions where detailed nearby plants contribute more instances. Large, nearby plants remain animated, while distant, small or off-camera plants are kept static when their motion is visually imperceptible. The demo submits only changed instances for update, and PTLAS rebuilds their partitions while retaining unchanged partitions for the next frame.

## Preparing reusable foliage assets using *ommlod*

The LOD-generation algorithms are available in [ommlod](https://github.com/nvpro-samples/vk_forest_ray_tracing/tree/main/libs/ommlod), a separate library designed for reuse in other applications. It provides mesh simplification, motion-aware skeleton simplification, OMM proxy generation and baking through a C API, with GPU bake adapters for Vulkan and DirectX 12. The forest application uses these tools to generate LODs for each plant model. It processes models of the same species together so they can share OMM data.

On a cold load, the library generates LOD meshes and OMM proxy geometry on the CPU. Its OMM baking compute shader then traces the source geometry on the GPU in two passes. The first produces opacity data and determines allocation sizes; the second bakes proxy shading data.

The application manages GPU resources and submission, supplying a Vulkan command buffer or DirectX 12 command list into which the library records its baking dispatches.

At render time, hardware traversal uses the baked micromaps to resolve foliage opacity. The application's hit shaders read the baked UVs, normals and material references to shade the proxy geometry under dynamic lighting. The [integration notes](https://github.com/nvpro-samples/vk_forest_ray_tracing/blob/main/libs/ommlod/INTEGRATION_NOTES.md) explain how to connect the library to the application's scene data and shaders.

Preprocessing averages about 1 second per plant model on an Intel Core i9-14900K CPU and a GeForce RTX 4090 GPU. The application caches generated LOD assets on disk to make subsequent startups even faster.

## Implementation: a frame on the GPU

Figure 3 outlines the frame pipeline. Plant assets and terrain cluster templates are prepared at startup and reused every frame. Each frame, the application updates plant instances and generates terrain clusters. The discussion below focuses on the most notable implementation choices.

![GPU frame pipeline](frame_pipeline.svg)

*Figure 3\. Shaders manage plant instances and generate terrain; both paths feed an indirect PTLAS build. Foliage passes update the stamp map used for terrain displacement, and feedback guides plant LOD selection and terrain tessellation in subsequent frames.*

**Plant management stays on the GPU.** Compute shaders select plant LODs, allocate instance indices, compute transforms and generate PTLAS update records. They also produce the operation counts consumed by the indirect PTLAS build. The CPU submits the sequence of passes without needing to read back how many instances changed or how many updates to submit. Plant screen coverage from the previous frame guides LOD and animation decisions directly on the GPU.

**Instance indices persist across frames.** The application reserves a fixed pool of PTLAS instance indices. Different LODs have different numbers of moving parts and therefore need different numbers of instances. LOD changes enqueue allocation requests for the new parts. A garbage collection pass returns unused indices to a free list, and an allocation pass assigns available indices to the requested parts. Separating request generation, garbage collection and allocation into shader passes enables lock-free queue and list management. Plants at unchanged LODs retain their indices.

**Branch animation is stateless.** Each part's transform is computed directly from the simulated wind field, time and the source tree model's skeleton and rigidity constants. The application does not maintain a separate evolving simulation state for every branch. This reduces per-instance memory and allows each part's transform to be evaluated independently, so all parts of a plant can be updated in parallel.

**Partitions are adaptively sized by instance count.** The application counts active instances in a regular spatial grid and builds a quadtree over those counts. It uses this hierarchy to group cells into PTLAS partitions, targeting 1,024 instances per partition. Partition indices are allocated from a pool and remain assigned while their quadtree regions stay selected, keeping the partitioning stable across frames.

**Terrain separates topology from positions.** The application prebuilds tables of cluster templates for tessellated triangle and quad patches, indexed by edge subdivision counts. Terrain patches can therefore reuse the same connectivity with different displaced vertex positions.

Terrain subdivision starts with a coarse pass that handles low-detail tiles using tessellated quads. Tiles needing more detail enter a fine pass that evaluates individual cells, still using quad templates where possible. Cells exceeding those templates' subdivision limits are split into triangles and recursively refined until each patch fits a tessellated triangle template. This keeps the more expensive refinement focused where it is needed.

Shaders generate positions from heightmaps, vegetation stamps and material displacement. The cluster API instantiates CLASes from the selected templates and positions, then assembles the CLASes into terrain BLASes. A separate memory budget controller uses the previous frame's vertex count, read back to the CPU, to adjust tessellation density.

**Plant and terrain updates converge at PTLAS.** Both paths produce instance updates consumed by the indirect PTLAS build. Synchronization makes stamp-map changes visible before terrain positions are generated, completed terrain BLASes available to the PTLAS build, and the updated scene ready before ray tracing begins.

**Path tracing and volumetric lighting use bounded sampling budgets.** By default, rendering uses one sample per pixel (1 spp) and two bounces of indirect lighting. Next-event estimation (NEE) and multiple importance sampling (MIS) combine sun and sky light sampling with BSDF sampling. A spatial light grid, rebuilt on the GPU each frame, supplies local emitters for uniform sampling at each hit. Environment and local lights share a bounded shadow-ray budget. Procedural fog and simulated dust are ray marched in a separate compute pass after surface path tracing. The march runs at reduced resolution with single scattering and ray-traced shadows. A full-resolution pass applies the fog, then DLSS Ray Reconstruction denoises and upscales the image.

## Results

On an Intel Core i9-14900K with a GeForce RTX 4090, the demo stays comfortably above 60 FPS from closeups to sweeping forest vistas. PTLAS reduces total frame time by 25% compared with rebuilding a traditional TLAS in full every frame.

Scene assets and data structures occupy 6.0 GB of video memory (Figure 4).

The system automatically balances LOD asset memory against instance and PTLAS memory to minimize expected total memory. OMMs and cluster reuse make LOD assets cheaper, shifting the optimal balance. The combined footprint is 8× smaller than without either technique. This balance also keeps total memory relatively insensitive to biodiversity at a given planting density.

![VRAM breakdown](vram_breakdown.svg)

*Figure 4\. Scene assets and data structures total 6.0 GB, including textures, plant geometry, instance and PTLAS data, terrain and rendering buffers.*

By design, the simplification algorithms preserve silhouettes and aggregate shading across LODs. DLSS Ray Reconstruction smooths the remaining local shading differences alongside Monte Carlo noise. Its temporal denoising crossfades between LODs over multiple frames, keeping transitions visually seamless.

See the [paper](https://dl.acm.org/doi/10.1145/3820021) for detailed comparisons using its larger plant dataset.

## Limitations and future work

The demo targets foliage viewed from a few meters to several kilometers away. Very close views could use per-vertex skinning for a small pool of nearby plants to keep memory use low. This is outside the current demo's scope.

The demo assumes a relatively uniform biome and keeps detailed terrain maps and plant placements for the full 25 km² scene in GPU memory. Larger worlds would require streaming to control memory use. Worlds with distinct biomes could also stream plant LODs by region, keeping only the detail needed for each species in memory.

Smaller items like debris and grass tufts are scattered around the viewpoint. Rendering large grassy areas would require extending our approach to detailed animation of grass blades. 

The current scene focuses on terrain and vegetation. Future work could extend the same scene management to buildings, props and other world objects. 

## Getting started

Both the Vulkan and DirectX 12 implementations ship under the [Apache 2.0 license](https://www.apache.org/licenses/LICENSE-2.0) and build on Windows with Visual Studio 2022 and [CMake](https://cmake.org/download/) 3.22 or newer. Choose your API:

* **Vulkan:** [vk\_forest\_ray\_tracing](https://github.com/nvpro-samples/vk_forest_ray_tracing) requires [Vulkan SDK](https://vulkan.lunarg.com/sdk/home#windows) 1.4.350 or newer and support for [`VK_NV_cluster_acceleration_structure`](https://docs.vulkan.org/refpages/latest/refpages/source/VK_NV_cluster_acceleration_structure.html), [`VK_NV_partitioned_acceleration_structure`](https://docs.vulkan.org/refpages/latest/refpages/source/VK_NV_partitioned_acceleration_structure.html) and [`VK_EXT_opacity_micromap`](https://docs.vulkan.org/refpages/latest/refpages/source/VK_EXT_opacity_micromap.html).
* **DirectX 12:** [dx12\_forest\_ray\_tracing](https://github.com/nvpro-samples/dx12_forest_ray_tracing) uses the [DirectX Raytracing preview](https://devblogs.microsoft.com/directx/clas-ptlas-preview/#availability-and-prerequisites), which requires the preview Agility SDK, matching DXC, a supporting driver and Windows Developer Mode.

After cloning either repository with `--recursive`, configure and build from its root directory:
```
cmake -S . -B _build -DCMAKE_BUILD_TYPE=RelWithDebInfo
cmake --build _build --config RelWithDebInfo --parallel
```
To run the demo, we recommend an NVIDIA RTX GPU based on Ada or a later architecture, with at least 12 GB of video memory. Scene content ships separately, from [forest_ray_tracing_assets_20261112.zip](https://developer.download.nvidia.com/ProGraphics/nvpro-samples/forest_ray_tracing_assets_20261112.zip) (~3 GB download). Drag a `.nvforest` file onto the executable, or launch the demo with the scene's `.nvforest` configuration file:
```
vk_forest_ray_tracing.exe --forest "path\to\scene.nvforest"
dx12_forest_ray_tracing.exe --forest "path\to\scene.nvforest"
```
Take the demo for a spin: change the lighting and wind, fly through the forest, and explore its debug views. Figure 5 highlights some controls to get you started.

<img src="generated/forest_controls_annotated_v2.png" alt="Environment controls, LOD freeze buttons, key bindings and render mode highlighted in the forest demo" width="900">

*Figure 5\. Four control regions to try when exploring the forest.*

1. **Lighting and wind.** Use **Environment** (top right) to change lighting conditions and wind strength.
2. **Inspect LODs.** Click the tree and mountain buttons to freeze plant and terrain LODs, then move around to inspect the chosen detail throughout the scene.
3. **Explore and interact.** The key bindings panel (bottom left, toggled with **H**) lists controls for blast spells, flying an aircraft and placing light sources.
4. **Debug views.** In **Rendering**, change **Render mode** to inspect LODs, partitioning, or active animation.

For more information, see [IMPLEMENTATION\_NOTES.md](https://github.com/nvpro-samples/vk_forest_ray_tracing/blob/main/IMPLEMENTATION_NOTES.md), [INTEGRATION\_NOTES.md](https://github.com/nvpro-samples/vk_forest_ray_tracing/blob/main/libs/ommlod/INTEGRATION_NOTES.md), and the paper [*Real-time Path Tracing of Massive Dynamic Foliage*](https://dl.acm.org/doi/10.1145/3820021).




