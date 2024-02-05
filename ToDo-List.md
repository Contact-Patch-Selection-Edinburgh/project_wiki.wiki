To Do/Discuss/Decide:

1. Find a stable version of the planning code (the output need to be consistent with my code) and test it on the complex environment, and check why the simulation fails (Not working on this for a while, forgot about exactly why it fails on the complex environment). Previously, there were two issues: 1) we got too small contact patches at the border of the surface (need to filter out), 2) sometimes, it makes a footstep with large "height" changes

2. The robot's actually reachability is limited. It cannot make very large footsteps that implied by the reachability polytope. Therefore, should we enlarge urdf of robot to generate more diverse motions in simulation, or we should shrink the reachability polytope to ease the future robot exp tuning?
