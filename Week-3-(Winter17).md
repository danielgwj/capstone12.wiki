# Justin Bibler:
## Plans for Next Week:
* Implement shadows.

## Progress made this week:
* Figured out how to implement shaders into openrave.
* Got openrave running with warm cool shaders.

# Matt Huang:
## Plans for next week:
* Implement silhouettes.

## Progress made this week:
* Finally got modified version of openrave with warm cool shaders installed.
    * Solution was installing a fresh version of OpenRave into the /home/mcqueen folder. Additionally, we had to disable FCL to get OpenRave to compile.
* Installation guide found in repo.

## Problems Encountered:
* Had to go through many different version of OpenRave to finally find a working one.
    * Versions used: 
        * OpenRave Repo found on robotics computer - didn't work due to openrave module error.
        * Install script given to us by julio - didn't work because it lacked the qtcoin folder.
        * Latest stable branch from openrave github repo - didn't work because FCL couldn't compile.
        * Special branch off latest stable - didn't work because environment loading didn't work.
* Ran into many fixed directory paths in the qtcoin folder.
   

# Daniel Goh:
## Plans for coming week:
* Work on code with team.

## Progress since last week:
* Jan. 22 - Communicated with Julio regarding his previous shaders work with OpenRAVE
* Jan. 24 - Worked with team to test installation of OpenRAVE and researched on OpenRave installation method (checked all the required dependencies to get OpenRAVE running on Ubuntu 14.04).
* Jan. 25 - Worked with team to get previously implemented shaders to work with OpenRAVE.
* Jan. 26 - Finally got previously implemented warm cool shaders into OpenRAVE (installation guide uploaded to repo).

## Problems encountered this week:
* Previously implemented qtcoinrave plugin can not be properly implemented as described in Julio's readme. The packaged version of OpenRAVE would not be able to utilized the qtcoinrave plugin, thus we opted to compile and install OpenRAVE from source. (https://github.com/rdiankov/openrave)
* We found a hardcoded paths in the compilation code in which the qtcoin viewer uses to access the shader files.