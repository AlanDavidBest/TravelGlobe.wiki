Working with a 3D view benefits from some background knowledge on how the technology works.

## TL;DR
The team confused screen x,y with globe lat/long.

## What is Cartesian anyway:
In mathematics Cartesian is a very simple idea. It describes a system based upon measurements on a plane along two axis. Each axis has the same units of measure and is uniform (i.e. if you draw a grid at each unit increment on both axis it production an infinite plane of squares that are all exactly the same size).

This is then extended to Cartesian geometry where the same concept is now applied in three dimensions. In this case if we drew a grid at each unit increment on the three axes the space is filled with uniform cubes.

## Where is the confusion with Cartesians ?
The software we have used contains [^Cartesian2] and [^Cartesian3] points. When you interact with the viewport, mouse interaction for example, it returns a Cartesian2 containing the x,y of the point on screen. 

We cannot use that information directly to determine which point on the globe (a Cartesian3 value) the user was clicking on. There is no simple conversion from a Cartesian2 to a Cartesian3 for the scenario. 

Instead we have to generate a Ray-cast and work out what point on the sphere was hit (if any). This then gives us the Cartesian3 point on the sphere that
the users has interacted with.

We now have an additional problem that the Cartesian3 is actually the point on the intercepted object. Luckily for us the Resium software automatically converts this from the Vector3 to the lat/long of the point on the globe.

[^Cartesian2] Contains X,Y values that represent a point on a 2D plane <br>
[^Cartesian2] Contains X,Y, Z values that represent a point on a 3D plane

References:
- *Latitude, Longitude and Coordinate System Grids* https://gisgeography.com/latitude-longitude-coordinates/