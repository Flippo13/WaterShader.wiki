# Water Shader
![](https://github.com/Flippo13/WaterShader/blob/master/images/WaterShader.png)

## Hardware

* HP Envy 
* AMD Ryzen 5 2500U Radeon Vega Mobile Gfx
* AMD Radeon Vega 8 Graphics

## Short Explanation

Ever since I learned about shaders I have been interesting in trying to write my own water shader. As someone who has been sailing since a young age, the idea of simulating water appealed a lot to me. So I was very happy that I got to do it for this assignment. To make something look like water the main things you need are a plane , reflection, refraction and some moving waves add a blue color to it and it will like very realistic already. In my case both the reflection and refraction are made using FBOs (OpenGl tutorial: https://learnopengl.com/Advanced-OpenGL/Framebuffers). The reflection texture is rendered from a mirrored camera, which is mirrored from the plane. Because the plane object is on the xz plane all that had to be done to mirror the camera is to scale the viewMatrix with a y value of -1. The refraction texture is rendered from the normal camera position. Clip planes are used to render everything above water level from the reflection matrix and under water level for the refraction matrix. Because the 2 textures have to be attached to a FBO the scene gets rendered a total of 3 times. One for the reflection, one for the refraction and the last one that renderers the scene normally. The water animations and waves are done with a duduv map of which the uv coords get updated. With a normal map the water can reflect light from the wave instead of just from its surface. 

**Evaluation Proposal:** Implement water and reflection into OpenGL and look into its effect on Frame Time by changing its properties and the scene setup. 

**About rendering water** Water simulation is widely used in video games and in film. There are many ways to realistically render water. One example I particular enjoyed learning about was how Nintendo makes used of just scrolling textures to make cheap, but still good looking water in their games; https://www.youtube.com/watch?v=8rCRsOLiO7k&t=652s . 
Rendering water can also get way more complicated at my graduation company they used Triton to render their water. Which makes very realistic looking ocean water: https://sundog-soft.com/features/ocean-and-water-rendering-with-triton/ .

# Resources on Water Shaders
* Kopeckly K.E. , (2007), Real-time water simulation and rendering using features of the latest OpenGL-capable graphics hardware 
* Water Rendering in Far Cry 5: https://www.youtube.com/watch?v=4oDtGnQNCx4

**This prototype** is based on the tutorial by ThinMatrix:  https://www.youtube.com/watch?v=HusvGeEDU_U&list=PLRIWtICgwaX23jiqVByUs0bqhnalNTNZh&index=1 , by the blog post by Jay Conrod: https://www.jayconrod.com/posts/34/water-simulation-in-glsl, and Lecture 5 from Advanced Tools.  the OpenGL Tutorial: https://learnopengl.com/Lighting/Multiple-lights . Build in the mge engine: https://github.com/Flippo13/WaterShader

# Reflection Point Lights on the Water


![](https://github.com/Flippo13/WaterShader/blob/master/images/lightShow.png)

For this test I added more and more point lights to the scene which are each reflected by the water shader and calculated the frame time. The frame time is a average amount of the first 16 seconds of rendering the scene. A longer time could be a good way to improve the data, but with the amount of time I had I chose to take the first 16 seconds each test. The number of lights added follow the Fibonacci sequence. The main I did this was because I figured that it would be easy to see at which number the frame time would spike. 

## Analyse

![](https://github.com/Flippo13/WaterShader/blob/master/images/graphLights.png)

In the graph above you can see that the amount of lights has no effect on the frame time until 233 and then you see it spike at 377. I decided to look a bit closer at where exactly the frame time starts to increase. 

![](https://github.com/Flippo13/WaterShader/blob/master/images/graphLightsSweetspot.png)

In the graph above you can see that the frame time stays low up until 250 lights. If you look at the first graph it shows that it hit 6 ms at 233 and in this one it kept under 0 until 260. So getting the average frame time from a longer test sessions could be a good idea for a improvement. But this does show that between 233 and 260 is the maximum amount of lights the water can reflect before it really starts impacting the frame rate. 

## Triangle Count Reflection Resolution

This was done with a screen resolution of 1980 x 1080. For this test I checked how adding a large number of triangle impacts the frame time. I also checked per triangle count what the impact on the frame rate is with 3 different settings for the resolution of the reflection shader (256x256 , 800x800 , 1600x1600). The scene consist of 2 planes (one for the water and one for the terrain) with each 2048 triangles. So each test already starts with 4096 triangles. The extra triangles all come from the Suzanna (monkey face) mesh which has 968 triangles. The refraction resolution is the same as the screen resolution.

![](https://github.com/Flippo13/WaterShader/blob/master/images/refResCompare.png)

In the image above you can see the effect of increasing the resolution of the reflection texture, to show this clear the refraction and distortion effect has been disabled. The higher the resolution the more pixels displayed, which makes the reflection more clear. 

![](https://github.com/Flippo13/WaterShader/blob/master/images/ResandTris.png)

In the image above you can see how the test is performed. By adding more Suzannas the total amount of triangles increases. 

## Analyse


![](https://github.com/Flippo13/WaterShader/blob/master/images/frameTimePerTrianleCountperRefRes.png)

In the graph above you can see how the frame rate decreases (a higher frame time) with the amount of triangles. There is also a increase of the frame time when you look at the higher resolutions. The frame time is the average frame time from 30 seconds. I did expect to see a exponential increase like with the lights, and looking at the last part it does seem that way. Somewhere between 875,296 triangles and 1,552,869 triangles the frame time starts to increase rapidly. For the future it is a good idea to look at a better way of calculating the average frame time, a few times small spikes happened which gives weird results. 


# Future Work

##First Test

To increase the amount of point lights that can be displayed at the same time without it impacting the frame rate, deferred rendering could be a solution: https://learnopengl.com/Advanced-Lighting/Deferred-Shading . It would also be interesting to look at HDR to improve the realism of the lights. https://learnopengl.com/Advanced-Lighting/HDR . I was also planning on adding the refraction depth buffer texture to the shader so I can change to alpha depending on how far a terrain fragment is from the water fragment. But I could not get that to work, just rendering the depth buffer texture displayed a purely white plane, instead of a gradient one like it should. 

##Second Test

Batch Rendering would be a good solution to increase the amount of triangles that can be visible at the same time. By implementing batch rendering it is possible to render a large amount of geometry in one draw call, instead of doing a draw call for each object. 


**NEXT UP** Real time ocean shader! 

