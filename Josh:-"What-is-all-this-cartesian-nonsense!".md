Working with a 3D view benefits from some background knowledge on how the technology works.

## What the hell is Cartesian anyway:
In mathematics Cartesian is a very simple idea. It describes a system based upon measurements on a plane along two axis. Each axis has the same units of measure and is uniform (i.e. if you draw a grid at each unit increment on both axis it production an infinite plane of squares that are all exactly the same size).

This is then extended to Cartesian geometry where the same concept is now applied in three dimensions. In this case if we drew a grid at each unit increment on the three axes the space is filled with uniform cubes.

Before looking at why Cartesians frustrated both Josh and Karam I will go over some basic concepts used in 3D software.

## Basic 3D 
![](https://www.xojo3d.com/images/projection.png)

| Type | Description |
| ----------- | ----------- |
| Scene | This is the whole environment of the virtual 3D model and contains the object needed to render a scene |
| View Frustum | This is the portion of the scene that could be visible from the camera's perspective |
| 3D Objects | This defines objects within the scene. Each object is described by both its geometry and its appearance |
| Geometry | This describes the physical shape of the object. It can be in the form of primitive shapes: sphere, cube, plane, etc or as a complex shape; which may be constructed from a set of primitive objects. |
| Mesh | the mesh describes the geometry is a more simple form using either triangles (tris) or quadrilaterals(quads). We can describe any shape in terms of three or four sided plane "meshed" together. |
| Vector3D | In most 3D software the points of the tris and quads are described by a vector3D. This is a simple data structure that contains the x, y and z coordinate of the point. |
| Materials | The material contains details about how light interacts with the model, from its texture to it specularity (shininess). The material is basically a collection of textures. |
| Texture | Generally you can think of textures as simple images that are applied or projected on the geometry. So we have an image of the Earth that is projected onto the sphere that then shows the landmasses. As hinted in the materials description a texture is used to provide more than the colour of the projection; there are other texture types that affect how the software models the interaction of light with the object.  |
| Lights | In order to visualise the scene the software needs to be what light sources are in the scene and how they behave. Lights can have a hue, intensity, shape and fallout properties. The different types of lights in 3D modelling to represent both real and artificial light sources |
| Camera | No need to explain what a camera is however you can also just consider the camera as your view of the scene |
| viewport | The viewport is part of the camera and it is a 2D plane that the 3D scene is projected onto. Again this is an over-simplication as the are numerous ways of describing a 3D scene as a 2D plain. [^RayTracing]|

[^RayTracing] The most common technique is called Raytracing. For each pixel in the 2D plane (viewport) the engine generates a [^Ray-cast]  perpendicular to the viewport and "fires" it into the scene. Once the Ray-cast is complete it uses the collected information to calculate the colour and intensity of the pixel.

[^Ray-cast] Using a starting point on or in-front of the viewport a ray is generated and fired into the scene. It follows the path of this ray until it collides with an object in the scene. Depending on the type of Ray-cast it could return information about this collision or continue with the Ray-cast. If it is continuing with the cast it calculates the deflection and projects the ray in the new direction. This continues until it reaches a predefined length or it reaches a light source. At which point the information about all collisions and the light source is returned.

## Ok but where is the confusion with Cartesians ?
The software we have used contains Cartesian2 and Cartesian3 points. When you interact with the viewport, mouse interaction for example, it returns a Cartesian2 containing the x,y of the point on screen. We cannot use that information directly to determine which point on the globe (a Cartesian3 value) the user was clicking on. There is no simple conversion from a Cartesian2 to a Cartesian3 for the scenario. Instead we have to generate a Ray-cast and work out what point on the sphere was hit (if any). This then gives us the Cartesian3 point on the sphere that
the users has interacted with.

We now have an additional problem that the Cartesian3 is actually the representation of the Vector3 of the intercepted object. Luckily for us the Resium software automatically converts this from the Vector3 to the lat/long of the point on the globe.


References:
- *THREEJS Funamentals* https://threejsfundamentals.org/threejs/lessons/threejs-fundamentals.html
- *Latitude, Longitude and Coordinate System Grids* https://gisgeography.com/latitude-longitude-coordinates/

