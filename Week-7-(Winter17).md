# Justin Bibler:
## Plans for Next Week:
* Implement shadows

## Progress made this week:
* Found a process to do multi-pass rendering in openrave.
* Implemented silhouettes with warm cool shading.

## Problems encountered this week:
* It was a major struggle to figure out why are silhouettes didn't work. If we implemented our own object it would work. However, all other models wouldn't be drawn properly with the silhouettes. We found out that the problem was that item.cpp was overriding our style implementation.

# Matt Huang:
## Plans for next week:
* Implement Shadows

## Progress made this week:
* Finally found how to do multi-rendering within qtcoinviewer.
    * This is done by creating a SoSeparator instance for every render pass and then adding it to the root.
* Implemented working silhouettes on top of warmcool shading. Required use of the SoShapeHints library and editing of item.cpp.

## Problems Encountered:
* We had a lot of trouble identifying why silhouettes would work with Open Inventor objects but not the hanoi scene. Turns out that the item.cpp folder was overwriting our cull functions. Disabling that resulted in success.

# Daniel Goh:
## Plans for coming week:
* Visit the Research Office in Kerr to inquire about IRB review for survey.
* Submit documentations and application for running study to the Research Office if needed.
* Visit client to inquire about preferred color schemes.
* Meet up with team to work on code.

## Progress made this week:
* Communicated to client regarding the progress of the project.
* Prepared documentation and example survey to review with the Research Office in OSU. This survey will be used as a performance metric for our team.

## Problems encountered this week:
* Oregon State University's website regarding studies requiring review is long-winded and confusing. Instead, I will be visiting the Research Office myself to get answers on any uncertainties regarding running a study.