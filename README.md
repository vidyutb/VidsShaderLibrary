<h1>Vid's Library of Shaders!</h1>

<h2>Overview</h2>
This is a repository for my personal Unreal shader library I have built up over time! For most of the post process stuff where I need a kernel there is no chance I am copy pasting that much node nor debuggin that type of spaghetti so I choose to just keep it purely in hlsl when possible. You may notice that there is a slight skew to making a lot of my shaders performant for mobile use case (or I atleast try to keep it in mind for my more expensive work) and thats just because in recent times I have done a lot more work on lower end embedded devices.

Since some/a lot of these shaders are custom hlsl snippets I have also included mirroring ".usf" versions in the project's Shaders directory. These are not actually implemented as global shaders or compiled or used anywhere but it just makes it easier to read without having to open up the Unreal project.

<h2>Contributing</h2>
This is really just a personal library that I am making available to the public, so I will try my best to keep this up to date with Unreal Engine versions and branch/tag accordingly. But if I fall behind and you really need it, please just fork as I am quite unlikely to review pull requests 😉


<h2>Watercolor Shader </h2>
The goal of the watercolor shader was to create a single pass post process material that could stylize a frame to emulate the paint washes and inklines that can be found in some styles of artwork. Here is a high level breakdown of the steps taken to achieve this effect:

- Start with a tiny edge preserving smooth using a 3x3 bilateral kernel (goal here is to turn detail into paint washes)
- Then we posterize to collapse the colors into a small pallete
- Next we run a sobel edge mask to create the ink lines
- Lastly we multiply in the paper and granulation noise textures and add some flow to perturb the surface

There was a lot of fiddling around I had to do with scene views and texel sizes and then also because of that I ended up mixing the scene uv and buffer uv's which made it behave really weird on non square aspect ratios. To fix that each scene sample is clamped to the camera's view rect and stepped in true buffer texels.

This shader is specifically tuned to be mobile friendly "out of the box" 😁 . But if you user lighterweight textures its already a 3x3 taps only single pass so it really should not be thaaaat bad... Majority of the effect comes from the palette + edge + paper so if you wanna remove features or just dial smoothing down for speed keep that in mind.

If on the other hand you wanna turn up the beauty knob and trade off performance just bump the kernel to a 5x5 or 7x7 if you really have the overhead and then use something like an anisotropic Kuwahara for a blur that is closer to a chunky brush patch. For something that is more temporally accurate (when you have a busy scene or high paced motion you want to perserve) you could try and run a screen space diffusion pass or accumulate the smoothed color (kinda how TAA works) to stabilize, if you get to the point of needing temporal consistency you would need to move this to a compute shader and use RDG to read the last frame otherwise you are forced to do a bunch of back and forth copying to render targets which is gonna tank perf in an real game setting.

### [Water Color Image Comparison Sliders](https://vidyutb.github.io/VidsShaderLibrary/)

<h3>Example Images</h3>

| Before | After |
|--------|-------|
| ![Before](docs/DownTownWest_Original.png) | ![After](docs/DownTownWest_Watercolor.png) |

**References:** 
- Bousseau et al., 2006 — “Interactive Watercolor Rendering with Temporal Coherence and Abstraction.” 
  - Link:  https://artis.inrialpes.fr/Publications/2006/BKTS06/watercolor.pdf
  - This link is what originally led me down this rabbit hole: https://artineering.io/styles/watercolor
- The blue noise textures are from this site: https://blog.demofox.org/2018/08/07/tiled-blue-noise/
