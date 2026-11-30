# Software-Rasterizer
a mini-GPU in python

Mesh: vertices (N,3), normals (N,3), faces (M,3) as NumPy arrays.
Framebuffer: color (480,640,3) uint8 and depth (480,640) float, starting at infinity.
Coordinates: right-handed, camera looks down −Z, front faces are counter-clockwise.
Handoff: the pipeline outputs, per vertex, screen x and y, depth z, 1/w, plus world position and normal for shading.
