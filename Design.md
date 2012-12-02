This is the overall design of the Ephenation client
# Deferred shading
The deferred shader compiles data from the [[G-buffer]].

# Chunk management
[[Data flow of a chunk]]

# Shaders
To help organize the shaders, the [OpenGL Shader Wrangler](http://prideout.net/blog/?p=11) is used (glsw).
In principle, it is a string manipulation library, used to combine sub strings into shaders.
This string manipulation is done from a common base, in [shaders/shader.cpp](https://github.com/larspensjo/ephenation-client/blob/master/Source/shaders/shader.cpp).

# Animation
[[Animation]] is based on the Assimp library.