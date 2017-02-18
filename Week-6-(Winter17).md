# Justin Bibler:
## Plans for Next Week:
* Remove the default shadow shaders and replace them with my own implementation.
* Work on combining the warm cool shaders into the shadow shaders.
* Improve the shadow shaders by stopping them from casting shadows onto other shadows.

## Progress made this week:
* Implemented shadows by using a a default class, shadow group class, within coin3d's extended library that we didn't have originally in our source.
* Made adjustments to the design document to reflect the usage of the shadow group class to create shadows in the simulation. These shadows are created by using shadow maps, and not by using my originally planned usage of shadow volumes. 

## Problems encountered this week:
* My implementation of the shadows blocks out the usage of other shaders. This is because the shadow group class uses it's own created vertex and fragment shader. We will most likely have to override and rewrite the shaders that the shadow group class is using.
* The current implementation of shadows is casting shadows through objects, creating an overlapped shadow effect.

# Matt Huang:
## Plans for next week:
* Try to access glCullFace and glDepthMask functions in qtcoinviewer for the silhouettes.
* Continue investigating multi-rendering in qtcoin.

## Progress made this week:
* Justin implemented shadows using the built in qtcoin3D widget.
* I altered the gooch shading code to add more color variety and smoother color transitions.
* Repaired silhouettes partially; still need access to depth mask and cull function for it to be fully implemented.
* Wrote progress report.
* Recorded progress report video.
* Revised design document. I personally revised the Gooch shading and silhouette sections.
* Combined the code I was working on with the code Justin had.
* Investigate alternative silhouette techniques (geometry shader, edge calculations).
* Made mock of our poster

## Problems Encountered:
* Still haven't figured out a way to do multi-rendering in qtcoin.
* Still haven't figured out how to use the depth mask and cullface function in qtcoin.

# Daniel Goh:
## Plans for coming week:
* Work on combining shadows and shaders with team.
* Work on silhouette with team.

## Progress since last week:
* Updated design document and technology review with Qualtrics.
* Compiled documents and revisions and uploaded on OneNote.
* Created digital poster draft and posted on OneNote.
* Maintained all OneNote related items.
* Created the midterm progress report document.
* Created presentation slide for the midterm progress report.
* Recorded the midterm progress report presentation with team.
* Put together the midterm progress report video.

## Problems encountered this week:
* Preparing the documents and editing the video was the most time consuming task for my week. Other than that, no problems were encountered.
