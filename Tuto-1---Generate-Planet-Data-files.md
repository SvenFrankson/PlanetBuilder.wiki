# Tutorial 1 - Generate Planet Data Files

## Intro

First step in order to create a Planet in Planet Builder is to generate the planet data files (.pdat files) in which the planet's block values will be stored.

The PlanetDataGenerator wizard allows you to generate the files and populate them with random datas.

The wizard engine uses a perlin-noise like method to generate 3D noise, which is then used to create a cube-shaped 2D noise representing the planet heightmap. Another method based on latitude computation sets block values on this heightmap, with more grass around the equator and more snow around the poles.

## Method

![](http://svenfrankson.github.io/wiki/img/planetbuilder/tuto_planetdatagenerator.png)

### 1) Open PlanetDataGenerator

Clic Window > PlanetDataGenerator

### 2) Pick a PlanetName and Size

**PlanetName** will be the name of the folder containing the planet data files. 
**Degree** is the log2 of the side of the cube-shaped 2D map.

Degree = 6 means the equator is 256 blocks long.
Degree = 7 means the equator is 512 blocks long.
Degree = 8 means the equator is 1024 blocks long.
And so on...

It is wise to try small values at first (Degree = 7 max), as the computation time will grow exponentially with the planet size.

**Overwrite** checkbox forces the wizard to overwrite an existing planet with the same **PlanetName**. Wizard will abort if there's already a planet with the same **PlanetName** and checkbox if left blank.

### 3) Create CubeMap

Clic **Create CubeMap** to start the planetdata generation. Depending on your hardware, it may take a while to generate datas for a planet with degree above 7.