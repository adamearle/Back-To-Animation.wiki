# Curve Net
Try really hard not to be enticed that this is Disney Pixar tech, When it comes to animators and Blender we have to ask ourselves is this really something that we want or can we do better than this? I believe we can do way better and it is closer than we think.
https://www.youtube.com/watch?v=PMCrk7H_knI&ab_channel=3DAnimationInternships

![image](https://github.com/adamearle/Back-To-Animation/assets/16330340/165c8c77-ec68-4990-8ab8-d8165ffda93d)


## How to do this in Blender
Great started example here of how it might look like
https://www.youtube.com/watch?v=VWzd1o3ydjM&ab_channel=LordCmac

## Recreating Deformer in Blender - Things to consider
1. The original surface needs to be stored. That means each vertex point of the surface needs to have its matrix filed away in a safe place.
1. Curves are either extracted or created on the surface.
1. Handles need to be oriented to the surface correctly.

## Life Beyond Curve Net
* Blender already has a built-in sculpting system.
* The AnimAll addon proves that vertices can be animated in space.
* At the moment there is no way of storing the surface (the vertex matrix data) in their original space.
* Storing the original vertex data means when the artist sculpts the mesh there is an offset for how the mesh can be calculated from and to.

### Benefits
* Implementation looks to be way easier than curve net.
* No special rigging required.
* If Blende doesn't have it already there could be a sculpting brush that returns the current animated sculpted mesh to it original position.
* Keyed sculpted poses could also be stored as Blender shapes automatically.
* An option to have Sculpted keys or selected sculpted keys be converted into blend shapes.

