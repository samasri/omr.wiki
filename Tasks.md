- [x] Run OMRCHECKER and make sure it works at least on AMD64
- [x] Go to class of this function, remove OMR_EXTENSIBLE, and remove all `self` calls
- [x] Document issue on Github
- [x] Analyze new OMR with new clang
- [x] Create issue on Github for current task (finding a function to vitualize)
- [x] Send candidate classes to Xiaoli
- [ ] Add virtual to functions in picked class
- [ ] Remove all selfs from from picked class
- [ ] Try to use `CallGraph` with new Clang
- [ ] Find function called minimum number of times
- [ ] Run OMR on OpenJ9

# To get results
- [ ] Draft an issue description and send it to Xiaoli (about changing from static polymorphism to hybrid)
- [ ] Virtualize `ELFRelocationResolver`
- [ ] Test if OMR will not break (`make useCall` and `make useIncrement`)
- [ ] Virtualize `CodeGenerator`
- [ ] Submit a PR to _github.com/eclipse/omr_