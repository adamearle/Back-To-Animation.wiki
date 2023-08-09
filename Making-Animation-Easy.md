How to make anything move or change over time and space?
Searching for solutions.

* Capture reference.
* Easily bring in references and animatics.
* Working with only one timeline.
* Visualise waveforms.
* Stop using the cursor and start using the sculpt grab tools.
* Get rid of rigging Ui pickers _(oh my gaaad, that so 1999)_
* Keep animators in the viewport and the timeline.
* Onion Skinning and Pinning keyframes for reference
* Motion Path could actually be the cure for FK and IK. At the moment animation in 3D is like driving a road under a car. Motion paths would be like driving a car along the road.
* Selection is decision-making. When it comes to animation we want to filter this down and keep it simple. How to simplify _(This is a big topic)_ ?
* Rotating from different positions.
* Lock it down. Is snaping a solution? Can we animate with the 3D cursor?
* Limited keyframing. Do we really need to keep auto/baking keys and simplifying keys? All of this could be built in and maybe ties in with motion paths.
* Compatability - How to send animation data to other software? Do we really need to? What about Games? .abc & mesh caching is that a solution?
* NO IK & NO FK - What we really want is straights and curves. Motion? Snaping? 3D Cursor? Locking/ Pinning.

## Facesets potential way of animating.
Facesets to simplify the process of mesh and rig switching frame by frame are a potentially practical approach.
> Edge Boundaries of the Facesets snaping to volume.
> Facesets As Selection handles.
> Facesets Switching Duplicating topology and switching geometry out.
> Facesets Rigging collection switching.
> Facesets can behave as sticky points objects to be attached to and move along with those points


1. Standardize Mesh Regions:
Facesets, you can create standardized regions of the mesh-like "left_eye", "mouth", "nose", etc. When swapping out a mesh, the tool can then use these Facesets to align the new mesh correctly, ensuring features match up.

1. Automate Weight Transfer:
Facesets can assist in targeted weight transfer. For instance, if a Facesets defines the "left_arm" area, weights can be transferred specifically to that area from an old mesh to a new one, ensuring more accurate deformation.

1. Facial Animation & Expression Swaps:
For characters, Facesets can be incredibly useful for facial animation. An animator could quickly swap out different facial expressions by selecting predefined Facesets and applying them to the character, creating an instant change in expression.

1. Rig Attachment Points:
Facesets can also define points where additional rigs or rig parts should attach. For example, if a character has a Facesets for "wings", a wing rig could automatically be attached at that position when the animator chooses to add wings.

1. Interactive Interface:
Imagine an interface where the animator simply clicks on a visual representation of the character's Facesets (e.g., a clickable face layout) and chooses from options like "swap to angry expression" or "attach horn rig".

1. Guided Weight Painting:
Face maps can act as a guide when weight painting. If an animator or rigger wants to tweak weights, the Facesetsp can highlight the region they're working on, making the process more intuitive.

1. Auto-Adjustment:
If an animator swap to a mesh with slightly different proportions, the Facesets can help in auto-adjusting the rig to fit the new mesh correctly, especially for facial rigs.

1. Seamless Transition:
With Facesets defining regions, transitions between different meshes can be smoother. For example, if a character is morphing from one form to another, Facesetss can ensure that the eyes, mouth, and other features transition seamlessly.

Facesets can be a powerful tool in simplifying the process of mesh and rig swapping by creating a more intuitive, visual, and standardized way to work with different mesh regions. They can act as a bridge between the artistic intent of the animator and the technical requirements of the rigging system. Combining Facesets with a user-friendly tool or add-on could make the process even more streamlined for animators.




## Blender's Curve Modifier 
Curve Modifier is a powerful tool that deforms a mesh along a curve. This modifier is often used in animation to create non-linear and more organic transformations. Combining this with bones and Facesets can indeed unlock interesting opportunities.

How Facesets and curves could work together:

1. Curve-Based Bone Manipulation:
The most straightforward application is to use curves to drive the deformation of bones, which in turn deform the mesh. This is especially useful for creating complex, smooth movements. For example, instead of having a series of bones for a spine with individual rotation controls, you could create a curve that represents the path of the spine. The bones follow this curve, allowing for more organic and easily controllable spine movements.

1. Localized Deformation with Facesets:
You could also use Facesets in combination with curve modifiers for localized deformations. For instance, imagine you have a Facesets for a character's belly region. You could apply a curve modifier that only affects Facesets, allowing for easy and direct control of belly deformation, which is great for breathing animations or portraying weight.

1. Flexible Facial Rigging:
For facial animation, you could use Facesets to define regions of the face, and curves to drive the movement of those regions. For example, a curve could be used to animate a smile or frown, with the Facesets ensuring that only the mouth region of the mesh is affected.

1. Advanced Expression Control:
The Curve modifier can also be used to create more advanced facial expressions by allowing bones in the facial rig to follow custom paths. This can create more nuanced and unique expressions. The Facesets can help to isolate the influence of these deformations to specific parts of the face.

1. Procedural Animation and Rigging:
Curves can also be used procedurally to generate animation or rigging effects. For example, you could create a setup where a wave-like motion is sent down a curve, which drives the movement of bones aligned to that curve, resulting in an automatic, wavy motion of a character's appendage.

1. Simplified UI with Curve Controls:
Curve Controls could be added where animators can simply draw or modify curves directly to animate the facial features or other regions defined by Facesets.

1. Pen Tool or Curve sculpt tool driving the animation keyframing the points of the curve


The combination of Curve Modifiers, bones, and Facesets could provide a more organic and intuitive way of manipulating and deforming characters. By having these systems interact with each other, you create a system that's both powerful and user-friendly, giving artists the control they need in a straightforward manner. This way, they can focus more on the creative aspect of animation rather than dealing with the complex technicalities of rigging.




## Blender's Weight painting
The idea of integrating weight painting, curves, and Facesets together offers a new level of control over deformation and mesh manipulation. Let's explore how this could work:

1. Localized Weight Painting with Facesets:
Facesets can serve as a guide to confine the area for weight painting. For instance, if you have a Facesets of a character's arm, you could restrict weight painting to this specific region, ensuring you don't unintentionally influence other parts of the mesh. This is extremely helpful in managing complex characters with many overlapping parts.

2. Curve-Controlled Weight Distribution:
You could use a curve to control the weight distribution across a particular Facesets. By adjusting the curve, you're effectively controlling how weights are distributed across that specific region of the mesh. This can allow for very fine control over deformations and how they taper off across a region.

3. Dynamic Weight Adjustment with Curves:
Curves could also be used to dynamically adjust weights. Example: a character's arm is bending, a curve could be used to adjust the weights of the vertices along the bend to create a more natural deformation.

4. Interactive Weight Painting UI:
In a potential tool UI, you could have an interactive representation of the Facesets where you could draw a curve directly on it to control the weight distribution. This can provide a more intuitive and visual approach to weight painting.

5. Curve-Driven Morphing:
For more advanced applications, Keyframe the vertices, and curves driving blend shape or morphing effect, with weights controlling the strength of the Shape key for different parts of the Facesets. Useful for creating localized effects like a bulging muscle during a strong movement.


The fusion of weight painting, curves, and Facesets provides a robust and flexible system to control mesh deformations. It would let artists manipulate weights in a more visual and intuitive way, reducing the complexity of weight painting and making the process more artist-friendly. The aim would be to have a toolset that enhances the artistic control over character animations in Blender.