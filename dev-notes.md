## PxrSurface glsl shader

### Problems

* PxrSurface has 125 parameters, but GPUs have a limited number of samplers.
  * Implement various combinations of lobes that fit various classes of GPUs.
  * 16 TMUs (Texture Mapping Units) seems standard (aka the bare minimum), but the Nvidia Titan GX has 224 TMUs and pro GPUs often have 128 TMUs.