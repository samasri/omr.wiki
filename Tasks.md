# OMRStatistics
- [x] Run OMRCHECKER and make sure it works at least on AMD64
- [x] Analyze new OMR with new clang
- [x] Create issue on Github for current task (finding a function to vitualize)
- [x] Send candidate classes to Xiaoli
- [x] Use new clang to analyze the new OMRStatistics code successfully. ([issue #40](https://github.com/samasri/omr/issues/40))
    - [x] Install a newer version of clang on server (via Moein's help)
    - [x] Sync _samasri/omr_ fork with _eclipse/omr_ to get updated source code
    - [x] Change makefile to use `clang++-5.0` instead of clang
- [ ] Fix errors when running OMRStatistics on OpenJ9 ([error list](https://github.com/samasri/omr/blob/master/tools/compiler/OMRStatistics/doc/Errors%20Compiling%20OpenJ9%20with%20Clang/Error%20Summary.md))
- [ ] Use `CallGraph` with new Clang ([issue #48](https://github.com/samasri/omr/issues/48))

# To make an impact on the OMR project
- [x] Draft an issue description and send it to Xiaoli (about changing from static polymorphism to hybrid)
- [x] Virtualize `ELFRelocationResolver`
- [x] Test if OMR will not break (`make useCall` and `make useIncrement`)
- [x] Create PR to my repository with the changes
- [x] Check with Matthew what is his suggestion about `OMR_EXTENSION`
- [x] Edit PR to my repository with the Matthew's suggestion
- [x] Create PR to _eclipse/omr_ Github repo.
- [ ] Run OMR on OpenJ9 ([issue #39](https://github.com/samasri/omr/issues/39))(due date: 24.05.2018)
    - [x] Build OpenJ9 in Docker. 
    - [x] Get the OpenJ9 source file list that is supposed to be processed by _OMRStatistics_
    - [x] Configure the tool with the right includes
    - [x] Run _OMRStatistics_ on all archs
    - [x] Document errors in cross compilation
    - [x] Fix error to successfully compile all CodeGenerator source files
    - [x] Run _OMRStatistics_ successfully on CodeGenerator source code (in all archs)
- [ ] Update the database with new results about function overrides
- [ ] Make a list of all overriden functions in `CodeGenerator` (in OMR and OpenJ9) for Xiaoli to pick API functions
- [ ] Virtualize functions of `CodeGenerator` that are overridden in OpenJ9
    - [ ] Remove `self()` from all calls of such functions
    - [ ] Add virtual to declarations of such functions
- [ ] Submit a PR to _github.com/eclipse/omr_

# Logistics
- [x] Add examples to the issue draft
- [x] Change Foreseen Issues to make it presentable in the issue draft
- [x] Create agenda for new meeting (with visualization)
- [x] Post issue on _eclipse/omr_