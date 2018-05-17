- [x] Run OMRCHECKER and make sure it works at least on AMD64
- [x] Analyze new OMR with new clang
- [x] Create issue on Github for current task (finding a function to vitualize)
- [x] Send candidate classes to Xiaoli
- [ ] Add virtual to functions in picked class
- [ ] Remove all selfs from from picked class
- [ ] Try to use `CallGraph` with new Clang
- [ ] Find function called minimum number of times

# To get results
- [ ] Draft an issue description and send it to Xiaoli (about changing from static polymorphism to hybrid)
- [ ] Virtualize `ELFRelocationResolver`
- [ ] Test if OMR will not break (`make useCall` and `make useIncrement`)
- [ ] Run OMR on OpenJ9
- [ ] Virtualize functions of `CodeGenerator` that are overridden in OpenJ9
    - [ ] Remove `self()` from all calls of such functions
    - [ ] Add virtual to declarations of such functions
- [ ] Submit a PR to _github.com/eclipse/omr_