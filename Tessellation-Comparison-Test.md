# Tessellation Comparison Test

![](https://github.com/PancakeB0Y/TesselationTesting/blob/main/wiki/images/Cover.jpg?raw=true)

## Brief Description:

Tessellation in 3D rendering is the process of dividing object into suitable structures for rendering. Among others, the tessellation processing time is determined by its tessellation factor:
* Tessellation factor: How many times each edge is subdivided. Increasing the tessellation factor results in more vertices and triangles per mesh but also higher detail

For the purposes of this test I will be comparing different tessellation factors for wall textures (substances) that are placed on a flat plat mesh. Increasing the tessellation factor allows the mesh to warp according to its height map, turning the flat plane into an actual 3D wall with cracks and crevices.

**Testing environment:** For the testing I have a Unity scene with a procedurally generated city. All the buildings in the city use these wall textures. The camera follows pre-determined points across the city and records the frame rate. The tessellation factor of the textures and the amount of vertices in the scene are a significant cost of the total rendering time.

**Evaluation Proposal:** Implement tessellation for textures in Unity and compare the FPS using different tessellation factor values and across different triangle counts in the scene.

**Relevance:** Tessallation is widely used in modern games to improve their level of realism (Tatarchuk, Barczak, & Bilodeau, 2010). I has been used for mesh refinement since the early 2000s (Boubekeur & Schlick, 2005) and up to the high definition render pipeline in Unity 3D (Unity 3D HDRP Manual - Tessellation).

* Tatarchuk, N., Barczak, J., & Bilodeau, B. (2010). Programming for real-time tessellation on gpu. AMD whitepaper, 5(3).
* Boubekeur, T., & Schlick, C. (2005). Generic mesh refinement on GPU. Generic Mesh Refinement on GPU, 99–104. https://doi.org/10.1145/1071866.1071882
* Unity 3D HDRP Manual - Tessellation. (2025, June 17). Retrieved from https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition@12.0/manual/Tessellation.html

## Comparing Tessellation Factors

![The chart shows the results for the average FPS across 17 different tessellation factor values.](https://github.com/PancakeB0Y/TesselationTesting/blob/main/wiki/images/chart1.png?raw=true)

## Analysis

![](https://github.com/PancakeB0Y/TesselationTesting/blob/main/wiki/images/TF%201-32.png?raw=true)
![](https://github.com/PancakeB0Y/TesselationTesting/blob/main/wiki/images/TF%2036-64.png?raw=true)

## Comparing City Sizes

![The chart shows the results for the average FPS across 6 different scenes and the corresponding triangles in the scenes.](https://github.com/PancakeB0Y/TesselationTesting/blob/main/wiki/images/chart2.png?raw=true)

## Analysis

![](https://github.com/PancakeB0Y/TesselationTesting/blob/main/wiki/images/Cities.png?raw=true)