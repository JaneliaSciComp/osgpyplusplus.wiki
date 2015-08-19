* Edit src/CMakeLists.txt to increment OSGPYPP_PATCH_VERSION version number to, say, "06" (Use two digits, because version will be convolved with OSG patch version)
* Commit all changes
* Rerun CMake
* Build "InstallerWin32" rule (look for result in build_cmake/stage/dist)
* Install and test the new binaries
* Set tag at current revision
* Push code to github, remember to "Include Tags"
* Publish release at github
  * Including binary installer
* Increment version number for next time in CMakeLists.txt to, say, "07pre"
