## What is a bone?
At the moment a bone seems to be a point in space that can connect to other points in space.
Bones are connected with meshes through deformations parenting and Constraints
* Bones
* Mesh
* Deformer
* Constraints


## How to simplify bones? Do we need them?
* Blender Bones are interesting because they're made up of 2 points in space, the head & tail.
* Perhaps animating the bones switching direction the bone count is changing
* Rigs could be made from curves that deform the mesh bone can drive the deformation of the curve with bones being constantly switched out.
* If curves can drive the mesh, then do we really need bones at all? 
> Keyable Curve points
> IK FK how does that work? Auto Ik Made available of all parented objects? 
> 1. One curve object or multiple curve objects for rigging?
> 1. When animating points vertice could become bigger to act more like handles this could be a checkbox. When points are keyframed they change in size
> 1. Color code curves similar to bones and meshed for better readability, this should also roll over into hair for grooming hair 
* Facemaps could be used as
> 1. Bones. Bones kept as they are, or bones as editable meshes, this would offer a fast more accurate weight painting experience.
> 1. Handles for the animator to manipulate. 
> 1. Facemap view for animators. This would act as a way to show the animator's controls on the mesh for manipulation. Overlay check box
> 1. Facemap Collections/ Layer/ groups would as act as a way of having different facemap setups. Essentially being a different rigging setup. This would act as a single extra keying layer for switching out the facemap rigs.
* Changing pie

## What does a bone need to do? 
* Be keyframe
* Move in space
* Manipulate designated objects

## Reinventing weight painting, do we need it?
*
*
*

## What does a rig need to do?
A rig's purpose is to assist the animator in creating the impression of movement
* Assist
* Impression
* Movement

## What are bone limitations?
* It's a single point in space
* It can only be connected with other bones directly
>1. Other connection methods
>1. Use deformers for connecting with geometry.
>1. Constraints
*


## What does a bone need to do?
Would be good if all of this was at a frame-by-frame level.
* Attachable
* Flexible
> * Straight
> * Curve (Bend) 
* Replaceable
* Physics
> * Spring Bones https://github.com/artellblender/springbones/blob/master/spring_bones.py

