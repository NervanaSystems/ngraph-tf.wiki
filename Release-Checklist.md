1. Create new branch
2. Upgrade ngraph version:
*  Update build_ngtf.py —> nGraph version number (ngraph_version)
*  Update CMakeLists.txt —> nGraph version number (GIT_TAG)
*  Update bazel/WORKSPACE (sha25, strip_prefix and urls)
3. Update version.cc: NG_TF_MINOR_VERSION, NG_TF_PATCH_VERSION. NG_TF_VERSION_SUFFIX as necessary
4. Update python/setup.in.py: The line that says 'version'
5. Update the README.md
6. PR new branch to master branch
7. Once merged to master, merge the master to the release branch (eg, r0.12)
8. Create a new release