## Scene file is really heavy once a Planet is generated.

Each Planet contains many procedural meshes, which are not yet generated at runtime, and then have to be serialized (saved) by Unity. Sadly, it's not compressed, and while built game will not weight so much (~20 Mo with one huge planet and a few assets), scene file size might grow a lot. Can and will be solved any time soon.

## Generating MeshColliders at runtime freezes game a lot.

Because generating MeshColliders takes a lot of time if done before runtime, I chose to do it at runtime. But then, it may provoque CPU overhead easily.
You might solve this issue a bit, by reducing PlanetChunck size.

Open "PlanetUtility.cs", and replace

`static public int ChunckSize {`
`get {`
`return 32;`
`}`
`}`

by

`static public int ChunckSize {`
`get {`
`return 16;`
`}`
`}`

But not this will increase draw calls (by a 4 factor), unless you reduce your Planet size by one.

I have some ideas to solve this, but as MeshCollider instanciation costs a lot of computation, some cpu overhead might be unavoidable.

## Vegetation provokes framerate drop/crash Unity/set my cpu on fire.

Vegetation Wizard is so poorly optimized it's not possible to use it with Planets bigger than size 5 ou 6. It was written when 6 was a size limit, but when it has been pushed to 8-9, Vegetation Wizard reached it limits. Do not use it unless it rewritten, and keep in mind you should save your scene before letting him compute anything.