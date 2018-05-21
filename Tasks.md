- [x] Run OMRCHECKER and make sure it works at least on AMD64
- [x] Analyze new OMR with new clang
- [x] Create issue on Github for current task (finding a function to vitualize)
- [x] Send candidate classes to Xiaoli
- [ ] Use new clang to analyze the new OMRStatistics code successfully. ([issue #40](https://github.com/samasri/omr/issues/40))
- [ ] Use `CallGraph` with new Clang ([issue #48](https://github.com/samasri/omr/issues/48))
- [ ] Run OMR on OpenJ9
- [ ] Find function called minimum number of times

# To make an impact on the OMR project
- [x] Draft an issue description and send it to Xiaoli (about changing from static polymorphism to hybrid)
- [x] Virtualize `ELFRelocationResolver`
- [x] Test if OMR will not break (`make useCall` and `make useIncrement`)
- [x] Create PR to my repository with the changes
- [ ] Virtualize functions of `CodeGenerator` that are overridden in OpenJ9
    - [ ] Remove `self()` from all calls of such functions
    - [ ] Add virtual to declarations of such functions
- [ ] Submit a PR to _github.com/eclipse/omr_