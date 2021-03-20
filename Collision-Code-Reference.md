Collision code is a convoluted mess in this package. Using Unity's 2D physics system apparently gives you terrible game feel and little control over said feel; as such, I decided early on to completely eschew all parts of Unity physics and replace colliders with raycast-based collision based on Sebastian Lague's platformer tutorial. Deciding to go this route might have been right at the time. Refining this system over the years has been a headache. I've now decided to go ahead and fully document this swarm of bees so I never have to suffer this again.

# The Basics of Raycast Collision

Instead of checking and correcting the intersection between two objects, raycast-based collision is accomplished by casting rays from points along the edges of a box. The rays will cast along the direction perpendicular to the edge, and their length, importantly, will be directly based on the object's velocity along this same axis. For conciseness, let's call an edges perpendicular direction (facing outward) its *normal* (I don't know if this usage is correct, I'm hedging a bit here), and let's call the velocity along the axis of the normal the *normal-aligned velocity*, or NAV.

In order to detect collisions accurately, a collider's edge will need to cast multiple rays. The more rays are cast along the length of an edge, the more precise the collision--or rather, the thinner objects can be without potentially missing the rays and slipping clean through. The bare minimum for a line to function is two, one on either end (sort of by definition, as without these two points you don't have the same line segment).

When a ray hits, **the length of the ray from start to hit replaces the NAV's magnitude.** (This is assuming typical operation, where the ray's length caps at the actual length of the NAV vector. If the ray is somehow longer than the NAV, the NAV's value is more correct and should be chosen.)

# Slope Handling
The basic algorithm for raycasting up a slope: do a typical NAV cast at the lowest possible point that could hit a slope (not tested on irregular polygons, or in fact any polygons). If the cast hits, and the angle is not outside any ranges you desire to set, the movement of the object is as follows:
> Let a = angle of slope and V = object's velocity.
> movement.x = cos(a) * V.x
> for climbing, movement.y = sin(a) * |V.x|
> for descending, movement.y = movement.y - (sin(a) * |V.x|)

I couldn't explain this to you if I wanted; I'm just taking it on trust (and play experience!) that this produces a vector which, although rotated to be parallel with the slope, has been lengthened so its X component is unchanged from before.