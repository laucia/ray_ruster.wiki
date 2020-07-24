# Seeing Through the box

## Bug

![bug](https://user-images.githubusercontent.com/1099964/88382357-95399480-cda8-11ea-9142-a46a7acaca5a.png)

A bunch of holes in the rendering !

## Diagnosis

![diagnosis](https://user-images.githubusercontent.com/1099964/88382422-b39f9000-cda8-11ea-8cd0-da973c7c3648.png)

Limiting the depth of the kdtree it becomes pretty obvious that the strategy for looking through boxes was wrong: the ray stops at the first leaf-box it encounters and stops if it doesn't hit a triangle in the leaf-box. It should look for the next intersecting leaf instead.


# Box Triangle intersection

Associating boxes and triangles can be pretty tricky. I initially didn't rely on centering the problem on the box and getting a radius but directly projecting the shape along the axis. 
AABB are represented by the 2 extremum points, and that didn't actually always project the right shape ...

![diagnosis](https://user-images.githubusercontent.com/1099964/88382770-738cdd00-cda9-11ea-8e14-151b042e5a56.png)