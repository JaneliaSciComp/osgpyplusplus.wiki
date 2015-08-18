* Edit src/CMakeLists.txt to increment OSGPYPP_PATCH_VERSION version number to, say, "6"
* Commit all changes
* Rerun CMake
* Set tag at current revision

> % cd build_cmake/stage

> % python setup.py bdist_wininst

* Test the new binaries
* Push code to github, remember to "Include Tags"
* Publish release at github
  * Including binary installer
* Increment version number for next time in CMakeLists.txt to, say, "7pre"
