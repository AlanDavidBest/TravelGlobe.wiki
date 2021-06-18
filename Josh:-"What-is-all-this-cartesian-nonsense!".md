Working with a 3D view benefits from some background knowledge on how the technology works.

## What the hell is Cartesian anyway:
In mathematics Cartesian is a very simple idea. It describes a system based upon measurements on a plane along two axis. Each axis has the same units of measure and is uniform (i.e. if you draw a grid at each unit increment on both axis it production an infinite plane of squares that are all exactly the same size).

This is then extended to Cartesian geometry where the same concept is now applied in three dimensions. In this case if we drew a grid at each unit increment on the three axes the space is filled with uniform cubes.

## The basic concepts.

     Scene
          3D Objects
               Geometry/Mesh
               Material/Texture
          Lights
          Camera
          viewport

![](https://miro.medium.com/freeze/max/400/1*w9N3YNv18J-B8zJ2vwROjQ.gif)

| Type | Description |
| ----------- | ----------- |
| Scene | This is the whole environment of the virtual 3D model and contains the object needed to render a scene |
| 3D Objects | This defines objects within the scene. Each object is described by both its geometry and its appearance |
| Geometry | This describes the physical shape of the object. It can be in the form of primitive shapes: sphere, cube, plane, etc or as a complex shape; which may be constructed from a set of primitive objects. |
| Mesh | the mesh describes the geometry is a more simple form using either triangles or quadrilaterals. We can describe any shape in terms of three or four sided plane "meshed" together. |
| Materials | The material contains details about how light interacts with the model, from its texture to it specularity (shininess). The material is basically a collection of textures. |
| Texture | Generally you can think of textures as simple images that are applied or projected on the geometry. So we have an image of the Earth that is projected onto the sphere that then shows the landmasses. As hinted in the materials description a texture is used to provide more than the colour of the projection; there are other texture types that affect how the software models the interaction of light with the object.  |
| Lights | In order to visualise the scene the software needs to be what light sources are in the scene and how they behave. Lights can have a hue, intensity, shape and fallout properties. The different types of lights in 3D modelling to represent both real and artificial light sources |
| Camera | No need to explain what a camera is however you can also just consider the camera as your view of the scene |
| viewport | The viewport is part of the camera and it is a 2D plane that the 3D scene is projected onto. This is the realisation of  |

We had the additional problem of a map, plus longitude/latitude projection onto a sphere
