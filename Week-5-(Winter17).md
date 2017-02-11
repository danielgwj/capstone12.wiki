# Justin Bibler:
## Plans for Next Week:
* Work on updating documents
* Work on creating demo video.
* Continue the shadow implementation.

## Progress made this week:
* Found a method to implement shadows using qt built ins.

## Problems encountered this week:
* Originally it was believed we would be able to find an openGL render loop to implement our changes into the system. However, we have figured out that attempting to access explicit openGL calls would be a waste of time, and that all rendering has to be done through the qt module.

# Matt Huang:
## Plans for next week:
* Try to find a way to implement shadows and silhouettes.
* Update design doc.
* Update progress report/make progress report video.

## Progress made this week:
* Created silhouette shader, but have not properly implemented it yet.
* Updated coin3D.
* Thoroughly went through qtcoinviewer.cpp

## Problems Encountered:
* We spent a lot of time trying to find the original main loop so that we could do double buffering. Ultimately we decided that this was a fruitless effort. For now, we'll have to use the provided qt submodules to implement silhouettes & shadows.
* Although shadow shaders have a specific submodule to implement them, silhouettes don't. 

# Daniel Goh:
## Plans for coming week:
* Work on document revisions and midterm progress report.
* Compile documents on OneNote and share the link with Kirsten.
* Continue to test the shadow functions provided within Coin3D.

## Progress since last week:
* Set up submodule to keep track of code changes and created instructions for submodule use.
* Searched for the render loop in the simulator and possible alternatives online.
* Justin was able to locate some built in functions for shadows within Coin3D.

## Problems encountered this week:
* The design and dependencies of the simulation is often confusing. 
* The lack of good documentation online is taking a lot of resources from the team, as we are forced to understand the code and dependencies through trial and error.