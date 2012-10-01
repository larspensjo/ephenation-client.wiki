This page describes the steps taken to make a chunk visible to the player. Every chunk has an address, constisting of three integers, making a 3D coordinate. Chunk 0,0,0 is this the middle of the world.

# render.cpp: DrawLandspace()
This function is called every frame. Depending on the view distance, a number of chunks are going to be needed. This list (`sListOfNearChunks`) is created and sorted on distances to the player. The list consists of chunk pointers (`chunk *`).

# chunk.cpp: ChunkFind()
As the world is unlimited in size, it is not possible to organize chunks in a 3D array. They are managed in a `std::map<ChunkCoord, chunk*> sWorldCache`.