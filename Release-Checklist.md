1. Create new branch
2. Upgrade ngraph version:
2.1 Update build_nttf.py —> nGraph version number (ngraph_version)
2.2 Update CMakeLists.txt —> nGraph version number (GIT_TAG)
2.3 Update bazel/WORKSPACE if ngraph version is bumping up
3. Update version.cc: NG_TF_MINOR_VERSION, NG_TF_PATCH_VERSION. NG_TF_VERSION_SUFFIX as necessary
4. Update python/setup.in.py: The line that says 'version'
5. Update the README.md
6. PR new branch to master branch
7. Once merged to master, merge the master to the release branch (eg, r0.12)
8. Create a new release