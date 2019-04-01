1. Create new branch
2. Update build_nttf.py —> nGraph version number (ngraph_version)
3. Update CMakeLists.txt —> nGraph version number (GIT_TAG)
4. Update version.cc: NG_TF_MINOR_VERSION, NG_TF_PATCH_VERSION. NG_TF_VERSION_SUFFIX as necessary
5. Update python/setup.in.py: The line that says 'version'
6. Update the README.md
7. PR new branch to master branch
8. Once merged to master, merge the master to the release branch (eg, r0.12)
9. Create a new release