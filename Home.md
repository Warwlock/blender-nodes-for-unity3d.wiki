# Blender Nodes for Unity
Blender Nodes for Unity adds general nodes from Blender to Unity Shader Graph like textures, converters. There can be little difference like the generated texture coordinate. But I hope this documentation helps out a little bit.

If you examine subgraphs, you can see some of them contains HLSL code. All of HLSL codes converted from GLSL so if you see a problem with conversion you can mention it.
# Getting Started
## Compability
You will need Unity version 2021.2 and above.  
Example assets made in URP but all subgraph should work HDRP and Built-In versions too.  
Some of subgraphs uses dropdown menu from Shader Graph 12. So be sure you downloaded Shader Graph version 12.

## Installation
Open `Window > Pacakge Manager` and search `Blender Nodes for Unity` in `My Assets`.  
Then import it.

## Example Assets
### All Blender Nodes
To see All Blender Nodes Shader Graph open `Assets > Blender Nodes > All Blender Nodes`. You can find all nodes grouped one by one.

### Example Scenes
For example scenes go `Assets > Blender Nodes > Examples` then open an example folder. Also you can find more information in every Example Scene's Shader Graph.
#### 4D Noise
An example of Noise Texture Node in 4D mode.
#### Blender Procedural Node
An example of usage of nodes and creating procedural shapes.
#### Magic Texture Example
An example about magic texture.
#### Special Nodes Example Scene
About Special Nodes, like Generated Texture etc.. See Using Special Nodes for more info.  

## Using Special Nodes
### Generated Texture Coordinates
Create two new Vector3 properties, and rename one of them to `FirstPoint` other one to `LastPoint`. Apply material to object. And add component from `Assets > Blender Nodes > SpecialNodeEditor`.   

### Random Object Info
Create a new Vector2 property and rename it to `RandomVector`. Apply material to object. And add component from `Assets > Blender Nodes > SpecialNodeEditor`.  

### Special Nodes Example Scene
Open scene from `Assets > Blender Nodes > Examples > Special Nodes Example`. And test it yourself.

## Create Your First Blender Nodes Shader Graph
1. First select a folder for locate your shader graph, create it with `Right Click > Create > Shader Graph` and open it.  
2. In the shader graph window, open create node menu and type `Noise Texture` and add it.  
3. Open create node menu again and type `Texture Coordinate` (or write only `Coordinate` for access faster) and add it.  
4. Now connect `Texture Coordinate Object Output` to `Noise Texture Vector Input` and connect `Noise Texture Color Output` to `Fragment Base Color Input`.   

Here is result:  

# Nodes and Explanations
You can find all nodes and explanations here. To get more information of usage the nodes, click to headers.
## Input
### [Geometry](https://docs.blender.org/manual/en/latest/render/shader_nodes/input/geometry.html)
Only general outputs included. Can be different from Blender's original Geometry Node.  

**Inputs**  
No input.  

**Outputs**  
> **Position:** Position of object in world space.  
**Normal:** Normal vector of object in world space.  
**Tangent:** Tangent vector of object in world space.  
**Back Facing:** 1.0 if the face is being viewed from the back side, 0.0 for the front side.  

## Color
### [BrightContrast](https://docs.blender.org/manual/en/latest/compositing/types/color/bright_contrast.html)
**Inputs**  
> **Color:** Standard color in.  
**Brightness:** Sets brightness of color. Positive numbers gives more bright and negative numbers gives more darken.  
**Contrast:** Makes bright areas brighter and keep dark ares dark.  

**Outputs**  
> **Color:** Standard color out.

***

### [Gamma](https://docs.blender.org/manual/en/latest/render/shader_nodes/color/gamma.html)
**Inputs**  
> **Color:** Standard color in.  
**Gamma:** Set gamma.

**Outputs**  
> **Color:** Standard color out.

***

### [Hue Saturation Value](https://docs.blender.org/manual/en/latest/compositing/types/color/hue_saturation.html)
**Inputs**  
> **Color:** Standard color in.  
**Hue:** Shifts hue like in HSV hue rotation.  
**Saturation:** Sets grayscale or colored image.  
**Value:** Controls overall brightness.  
**Factor:** Controls the amount of effect.  

**Outputs**  
> **Color:** Standard color out.  

***

### [Invert](https://docs.blender.org/manual/en/latest/compositing/types/color/invert.html)
**Inputs**  
> **Color:** Standard color in.  
**Factor:** Controls the amount of effect.  

**Outputs**  
> **Color:** Standard color out.  

***

### [MixRGB](https://docs.blender.org/manual/en/latest/compositing/types/color/mix.html)
**Inputs**  
> **Clamp:** Limits output between 1 and 0.  
**Factor:** Controls the amount of effect.  
**Color 1:** Standard color in for background.  
**Color 1:** Standard color in for foreground.  
**Blending Mode:** The Blend modes can be selected from select menu.  

**Outputs**  
> **Color:** Standard color out.  