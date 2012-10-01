This page describes the steps taken to make a chunk visible to the player. The content of a chunk can have four different states:

1. Compressed data in a byte vector.
1. Unpacked data in a 32x32x32 array.
1. List of triangles that represents visible faces of the blocks in the chunk.
1. The same list of triangles, but transferred to the graphics card.

Every chunk has an address, constisting of three integers, making a 3D coordinate. Chunk 0,0,0 is this the middle of the world.

# render.cpp: DrawLandspace()
This function is called every frame. Depending on the view distance, a number of chunks are going to be needed. This list (`sListOfNearChunks`) is created and sorted on distances to the player. The list consists of chunk pointers (`chunk *`).

# chunk.cpp: ChunkFind()
As the world is unlimited in size, it is not possible to organize chunks in a 3D array. They are managed in a `std::map<ChunkCoord, chunk*> sWorldCache`. If the chunk is unknown, it will not yet be listed in the map.
If the test is found on the local file cache, the compressed data is loaded immediately.
Instead, an empty chunk is created. This empty chunk will be used for drawing.