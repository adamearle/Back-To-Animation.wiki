How to make anything move or change over time and space?
Searching for solutions.

* Capture reference.
* Easily bring in references and animatics.
* Working with only one timeline.
* Visualise waveforms.
* Stop using cursor sculpt grab tools.
* Getting rid of rigging Ui pickers.
* Keep animators in the viewport and the timeline.
* Onion Skinning.
* Updated Motion Paths.
* Selection is decision making and when it comes to animation we want to filter this down and keep it simple. how to simplify _(This is a big topic)_ ?
* Rotating from different positions.
* Lock it down. Is snaping a solution?
* Limited keyframing - Hidden baked keys.
* Compatability - How to send animation data to other software? Do we really need to? What about Games? .abc is that a solution.
* NO IK & NO FK - What we really want is straights and curves. Motion? Snaping? 3D Cursor? Locking/ Pinning.

## Facemaps potential way of animating.
Facemaps to simplify the process of mesh and rig switching frame by frame are a potentially practical approach.
> Edge Boundaries of the face maps snaping to volume.
> FaceMaps As Selection handles.
> Facemap Switching Duplicating topology and switching geometry out.
> Facemap Rigging collection switching.
> Factmaps can behave as sticky points objects to be attached to and move along with those points


1. Standardize Mesh Regions:
Face maps, you can create standardized regions of the mesh-like "left_eye", "mouth", "nose", etc. When swapping out a mesh, the tool can then use these face maps to align the new mesh correctly, ensuring features match up.

1. Automate Weight Transfer:
Face maps can assist in targeted weight transfer. For instance, if a face map defines the "left_arm" area, weights can be transferred specifically to that area from an old mesh to a new one, ensuring more accurate deformation.

1. Facial Animation & Expression Swaps:
For characters, face maps can be incredibly useful for facial animation. An animator could quickly swap out different facial expressions by selecting predefined face maps and applying them to the character, creating an instant change in expression.

1. Rig Attachment Points:
Face maps can also define points where additional rigs or rig parts should attach. For example, if a character has a face map for "wings", a wing rig could automatically be attached at that position when the animator chooses to add wings.

1. Interactive Interface:
Imagine an interface where the animator simply clicks on a visual representation of the character's face map (e.g., a clickable face layout) and chooses from options like "swap to angry expression" or "attach horn rig".

1. Guided Weight Painting:
Face maps can act as a guide when weight painting. If an animator or rigger wants to tweak weights, the face map can highlight the region they're working on, making the process more intuitive.

1. Auto-Adjustment:
If an animator swap to a mesh with slightly different proportions, the face maps can help in auto-adjusting the rig to fit the new mesh correctly, especially for facial rigs.

1. Seamless Transition:
With face maps defining regions, transitions between different meshes can be smoother. For example, if a character is morphing from one form to another, face maps can ensure that the eyes, mouth, and other features transition seamlessly.

Face maps can be a powerful tool in simplifying the process of mesh and rig swapping by creating a more intuitive, visual, and standardized way to work with different mesh regions. They can act as a bridge between the artistic intent of the animator and the technical requirements of the rigging system. Combining face maps with a user-friendly tool or add-on could make the process even more streamlined for animators.