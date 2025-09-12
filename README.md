<h1>Vids Library of Shaders</h1>

<h2>Overview</h2>
This is a repository for my personal Unreal shader library I have built up over time, feel free to use it however you see fit! 


I am aware that Unreal recommends to write materials/shaders in nodes (and I do try and abide by that for the most part) but for the post process stuff where I need a kernel there is no chance I am copy pasting those many nodes nor debugging that type of spaghetti (and even if you collapse them into functions you end up with something really hard to navigate) so I choose to just keep it purely in hlsl.

You may notice that there is a slight skew to making a lot of my shaders performant for mobile use case (or I atleast try to keep it in mind for my more expensive work) and thats just because in recent times I have done a lot more work on lower end embedded devices. But I do try and also note paths to make these more useful on desktop or higher end devices in my notes.

Since some/a lot of these shaders are custom hlsl snippets I have also included mirroring ".usf" versions in the project's Shaders directory. These are not actually implemented as global shaders or compiled or used anywhere (yet) but it just makes it easier to read without having to open up the Unreal project.

**Current Mainline is running on UE5.4**

<h2>Contributing</h2>
This is really just a personal library that I am making available to the public, so I will try my best to keep this up to date with Unreal Engine versions and branch/tag accordingly. But if I fall behind and you really need it, please just fork as I am quite unlikely to review pull requests 😉


<h2>Watercolor Shader </h2>

A lot of this work is inspired by this paper: [Bousseau et al., 2006 — “Interactive Watercolor Rendering with Temporal Coherence and Abstraction.”] (https://artis.inrialpes.fr/Publications/2006/BKTS06/watercolor.pdf)

The goal of the watercolor shader is to create a single pass post process material that could stylize a frame to emulate the paint washes and inklines that can be found in some styles of artwork. Here is a high level breakdown of the steps taken to achieve this effect:

- Use post process buffer UV and derive view UV by normalizing buffer uv against camera view
- Start with a tiny edge preserving smooth using a 3x3 bilateral kernel
  - Gets us a cheap wash that reduces the really small details while still retaining the silhouette and high contrast boundaries
- Then we posterize to collapse the colors into a small palette
  - We want to compress the tones into flat shapes matching water color blocks as described in the paper below (Bousseau et al)
- Next we run a sobel edge mask to create the ink lines
  - This is specifically run on the luma values as its cheaper and more stable that doing it on RGB separately and combining
- Lastly we multiply in the paper and granulation noise textures and add some flow to perturb the surface

As you can see from the pipeline description above it is heavily inspired by the referenced paper but because I am doing a simpler version in a single pass with no temporal tracking its slightly different. To get closer to the paper's output we will need to move to RDG + compute shaders so that I can have a history buffer and keep the frames stable over time, this will also open up new features I would like to implement via the velocity buffer + history buffer.

Since this uses a compact 3x3 kernel, and half precision where possible it should be mobile friendly but just a warning it is not yet tested on mobile hardware. If you plan to use it for other mobile targets and run into issues here is some advice:
- Use as low resolution textures for the paper, grain, and flowmaps
- Majority of the effect comes from the palette + edge + paper so if you must remove features keep that in mind

If on the other hand you wanna turn up the beauty knob and trade off performance just bump the kernel to a 5x5 or 7x7 if you really have the overhead and then use something like an anisotropic Kuwahara for a blur that is closer to a chunky brush patch. For something that is more temporally accurate (when you have a busy scene or high paced motion you want to preserve) you could try and run a screen space diffusion pass or accumulate the smoothed color (kinda how TAA works) to stabilize, if you get to the point of needing temporal consistency you would need to move this to a compute shader and use RDG to read the last frame otherwise you are forced to do a bunch of back and forth copying to render targets which is gonna tank perf in an real game setting.

**Known Limitations**
- Because this is a single frame pass there is no temporal stability so things like TAA can blur edges and make effect look pretty bad
- Paper/grain in view space - need to move to world or triplanar mapping to avoid textures being screen space locked
- Edge ink uses luma colored edges would require an RGB based soma or to adapt logic to be hue aware

**To-Do**
- Lock to worldspace to fix screen locked textures
- Move to RDG + compute shader
- Try this out with a laplace edge detection

### [Comparison Sliders](https://vidyutb.github.io/VidsShaderLibrary/#watercolor)

<h3>Example Images</h3>

| Before | After |
|--------|-------|
| ![Before](docs/DownTownWest_Original.png) | ![After](docs/DownTownWest_Watercolor.png) |


| Before | After |
|--------|-------|
| ![Before](docs/StylizedProvencal_Original.png) | ![After](docs/StylizedProvencal_Watercolor.png) |

<h3>Performance Metrics</h3>

<h2>Downtown West Environment</h2>

| Condition        | Frame Time (ms) | Avg Draw Time (ms) | Post Process (GPU Visualizer, ms) |
|------------------|----------------:|-------------------:|----------------------------------:|
| **Without Effect** | ~22             | 0.17–0.19          | 1.31                              |
| **With Effect**   | ~23             | 0.21–0.24          | 1.41                              |

**Impact**: +1 ms frame time, +0.04–0.05 ms draw time, +0.10 ms post-process cost.

<h2>Stylized Provencal Environment</h2>

| Condition        | Frame Time (ms) | Avg Draw Time (ms) | Post Process (GPU Visualizer, ms) |
|------------------|----------------:|-------------------:|----------------------------------:|
| **Without Effect** | ~11             | 0.14               | 1.31                              |
| **With Effect**   | ~11             | 0.14–0.15          | 1.45                              |

**Impact**: negligible frame/draw time, +0.14 ms post-process cost.

**Shader Stats**
- Pixel shader: **4 texture samples**  
- Base pass vertex shader: **129 instructions**  
- Shader without lightmap: **103 instructions**

**Test Hardware**
- CPU: AMD Ryzen 9 5950X (16 cores)  
- Memory: 64 GB  
- GPU: Nvidia GeForce RTX 3080 Ti  


<h3>References</h3>

Papers:
- Bousseau et al., 2006 — “Interactive Watercolor Rendering with Temporal Coherence and Abstraction.” 
  - Link:  https://artis.inrialpes.fr/Publications/2006/BKTS06/watercolor.pdf
  - This link is what originally led me down this rabbit hole: https://artineering.io/styles/watercolor

Assets
- The blue noise textures are from this site: https://blog.demofox.org/2018/08/07/tiled-blue-noise/
- Paper textures are from here:
  - https://ambientcg.com/view?id=Paper001
  - https://ambientcg.com/view?id=Paper005

Demo Assets
- Used this for the downtown scene images: https://www.fab.com/listings/0faf8b5d-7a5f-4fee-a297-7a8efaba8896
- Used this for the stylized provencal scene images: https://www.fab.com/listings/ced19ea1-31ed-437f-ae64-2b6b1561fede
