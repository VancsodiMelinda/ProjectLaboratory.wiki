# Screenshots from the engine
## Low-poly scene made and shown in Blender.

## Texturing, normal mapping
Every model in the scene must have a diffuse and specular map, and optinally can have a normal map. The effect of normal mapping can be pretty visible when the scene contains light sources.
TODO: images

## Light sources and shadows
### Shadow acne
Demonstrating the artifact that comes from using shadow mapping in order to generate shadows. The shadow acne is removed by using a bias value.
TODO: images

### Rough shadow edges
Other effect is the rough edges of the shadows, which is smoothed out using PCF (percentage-closer filtering).
TODO: images

### Directional light
Scene with directional light and its casted shadows. The shadow map uses orthogonal projection in order to simulate parallel light rays coming from a very distant light source (eg. the sun).
TODO: images

### Point light
Scene with point light and its casted shadows. The shadow map is rendered from all 6 directions of the light source, and uses perspective projection to simulate light rays originating from 1 point. The light source uses attenuation to modulate the lightness with the distance from the light source.
TODO: images

### Spot light
Scene with spot light and its shadow. The shadow map can user either orthogonal or perspective projection.
TODO: images

### Projective texture mapping
Spot lights can project textures, while they also cast shadows. The sampled projected texture can be weighted in a way, that the original textures of the objects are still visible.
TODO: image

## Deferred rendering
Scene with 33 point lights, rendered with deferred rendering. The 1st rendering pass (geometry pass) produces the G-buffer using multiple render targets (MRT), and the 2nd rendering pass (lighting pass) uses the textures from the G-buffer to execute the lighting calculations.


## Skybox
Visualization of a large sky is implemented with skyboxes.


## Refraction, reflection
Objects can reflect and refract the sky by sampling from the skybox texture.

## Visualization techniques
### Depth buffer


### Outlining

### Post-processing

