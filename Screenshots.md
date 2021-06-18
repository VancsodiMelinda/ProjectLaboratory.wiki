# Screenshots from the engine
Here I collected a few screenshots from the graphics engine. I also give very brief descriptions on how the scene of the image was rendered.
## Low-poly scene made and shown in Blender.
A low-poly scene modeled, uv-unwraped and textured in Blender. This scene was made to showcase in the egnine and serve as a test model to load in.
![](https://github.com/VancsodiMelinda/ProjectLaboratory/blob/master/showcase%20material/screenshots/room%20scene%20in%20blender.PNG)

## Texturing, normal mapping
Every model in the scene must have a diffuse and specular map, and optionally can have a normal map. The tangent and bitangent vectors are generated after the model file has been loaded. The effect of normal mapping can be pretty visible when the scene contains light sources.
![](https://github.com/VancsodiMelinda/ProjectLaboratory/blob/master/showcase%20material/screenshots/normal%20mapping.png)

## Light sources and shadows
Three types of light sources have been implemented. The lighting calculations are using the Phong model, which is a component based model that uses ambient, diffuse and specular components to calculate the color of a fragment. The shadows casted by the lights and objects are made by shadow mapping, which requires the scene to be rendered from the light's point of view using a light space transformation.

### Shadow acne
Demonstrating the artifact that comes from using shadow mapping in order to generate shadows. The shadow acne is removed by using a bias value.
![](https://github.com/VancsodiMelinda/ProjectLaboratory/blob/master/showcase%20material/screenshots/lights/shadow%20acne.png)

### Rough shadow edges
Other effect is the rough edges of the shadows, which is smoothed out using percentage-closer filtering (PCF).
![](https://github.com/VancsodiMelinda/ProjectLaboratory/blob/master/showcase%20material/screenshots/pcf%20demo.png)

### Directional light
Scene with directional light and its casted shadows. The shadow map uses orthogonal projection in order to simulate parallel light rays coming from a very distant light source (e.g. the sun).
![](https://github.com/VancsodiMelinda/ProjectLaboratory/blob/master/showcase%20material/screenshots/lights/directional%20light%20scene%20with%20shadow%20map.png)

### Point light
Scene with point light and its casted shadows. The shadow map is rendered from all 6 directions of the light source, and uses perspective projection to simulate light rays originating from one point. The light source uses attenuation to modulate the lightness with the fragment distance from the light source.
![](https://github.com/VancsodiMelinda/ProjectLaboratory/blob/master/showcase%20material/screenshots/lights/point%20light%20scene.png)
![](https://github.com/VancsodiMelinda/ProjectLaboratory/blob/master/showcase%20material/screenshots/lights/point%20light%20shadow%20maps.png)

### Spot light
Scene with spot light and its shadow. The shadow map can use either orthogonal or perspective projection.
![](https://github.com/VancsodiMelinda/ProjectLaboratory/blob/master/showcase%20material/screenshots/lights/spot%20light%20scene.png)

### Projective texture mapping
Spot lights can project textures, while they also cast shadows. The sampled projected texture can be weighted in a way that the original textures of the objects are still visible.
![](https://github.com/VancsodiMelinda/ProjectLaboratory/blob/master/showcase%20material/screenshots/lights/projective%20texture%20mapping.png)

## Deferred rendering
Scene with 33 point lights, rendered with deferred rendering. The 1st rendering pass (geometry pass) produces the G-buffer using multiple render targets (MRT), and the 2nd rendering pass (lighting pass) uses the textures from the G-buffer to execute the lighting calculations. This is generally a much fater way to compute the expensive lighting calculations than forward rendering, thus making it possible to have much more light sources in the scene.
![](https://github.com/VancsodiMelinda/ProjectLaboratory/blob/master/showcase%20material/screenshots/deferred%20rendering%20gBuffer.jpg)
![](https://github.com/VancsodiMelinda/ProjectLaboratory/blob/master/showcase%20material/screenshots/deferred%20rendering%20scene.png)

## Skybox
Visualization of a large sky is implemented with skyboxes.
![](https://github.com/VancsodiMelinda/ProjectLaboratory/blob/master/showcase%20material/screenshots/skybox%20scene.png)

## Reflection, refraction
Objects can reflect or refract the sky by sampling from the skybox texture.
![](https://github.com/VancsodiMelinda/ProjectLaboratory/blob/master/showcase%20material/screenshots/skybox%20reflections.png)

## Visualization techniques
### Depth buffer
The depth values from the depth buffer can be visualized by converting the non-linear depth values to linear values.
![](https://github.com/VancsodiMelinda/ProjectLaboratory/blob/master/showcase%20material/screenshots/depth%20buffer%201.png)
![](https://github.com/VancsodiMelinda/ProjectLaboratory/blob/master/showcase%20material/screenshots/depth%20buffer%202.png)

### Outlining
Outlining objects is achieved by using a stencil buffer, and first rendering the object to be outlined in a slightly larger scale, then with normal scale. The difference from the scaling can be colored thus forming an outline around the object.
![](https://github.com/VancsodiMelinda/ProjectLaboratory/blob/master/showcase%20material/screenshots/outlining.png)

### Post-processing
Post-processing takes place in two rendering passes. The first pass renders the scene into a texture, and in the second pass this image can be altered in any way. Post-processing effects are for example: graycsale, night vision, kernel effects (sharpen, blur, edge detection), pixelation.

#### Scene with no post-processing
![](https://github.com/VancsodiMelinda/ProjectLaboratory/blob/master/showcase%20material/screenshots/postproc/normal%201.png)

#### Scene with inverted colors
![](https://github.com/VancsodiMelinda/ProjectLaboratory/blob/master/showcase%20material/screenshots/postproc/inverse%201.png)

#### Scene with sharpened edges using 3x3 sharpen kernel
![](https://github.com/VancsodiMelinda/ProjectLaboratory/blob/master/showcase%20material/screenshots/postproc/sharpen%201.png)

#### Scene with pixelated effect
![](https://github.com/VancsodiMelinda/ProjectLaboratory/blob/master/showcase%20material/screenshots/postproc/pixelate%201.png)