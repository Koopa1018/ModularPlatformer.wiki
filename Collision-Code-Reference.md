Collision code is a convoluted mess in this package, on account of not using Unity's built-in collider system but rather a system of raycasts. As such, I feel the need to document how it works exactly.

# The Basics of Raycast Collision

Raycast based collision is accomplished by casting rays from points along the edges of a box. The rays will cast along the direction perpendicular to the edge, and their length, importantly, will be directly based on the object's velocity along this same axis. For conciseness, let's call an edges perpendicular direction (facing outward) its *normal* (I don't know if this usage is correct, I'm hedging a bit here), and let's call the velocity along the axis of the normal the *normal-aligned velocity*, or NAV.

In order to detect collisions accurately, a collider's edge will need to cast multiple rays. The more rays are cast along the length of an edge, the more precise the collision--or rather, the thinner objects can be without potentially missing the rays and slipping clean through. The bare minimum for a line to function is two, one on either end (sort of by definition, as without these two points you don't have the same line segment).

When a ray hits, **the length of the ray from start to hit replaces the NAV's magnitude.** (This is assuming typical operation, where the ray's length caps at the actual length of the NAV vector. If the ray is somehow longer than the NAV, the NAV's value is more correct and should be chosen.)