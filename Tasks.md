# OMRStatistics
- [x] Run OMRCHECKER and make sure it works at least on AMD64
- [x] Analyze new OMR with new clang
- [x] Create issue on Github for current task (finding a function to vitualize)
- [x] Send candidate classes to Xiaoli
- [x] Use new clang to analyze the new OMRStatistics code successfully. ([issue #40](https://github.com/samasri/omr/issues/40))
    - [x] Install a newer version of clang on server (via Moein's help)
    - [x] Sync _samasri/omr_ fork with _eclipse/omr_ to get updated source code
    - [x] Change makefile to use `clang++-5.0` instead of clang
- [ ] Use `CallGraph` with new Clang ([issue #48](https://github.com/samasri/omr/issues/48))

# To make an impact on the OMR project
- [x] Draft an issue description and send it to Xiaoli (about changing from static polymorphism to hybrid)
- [x] Virtualize `ELFRelocationResolver`
- [x] Test if OMR will not break (`make useCall` and `make useIncrement`)
- [x] Create PR to my repository with the changes
- [x] Check with Matthew what is his suggestion about `OMR_EXTENSION`
- [x] Edit PR to my repository with the Matthew's suggestion
- [ ] Run OMR on OpenJ9 ([issue #39](https://github.com/samasri/omr/issues/39))(due date: 24.05.2018)
    - [x] Use [the instructions](https://github.com/eclipse/openj9/blob/master/buildenv/Build_Instructions_V9.md) to build OpenJ9 in Docker. 
        * PS: If make failed: execute `git checkout f66506e7a528340d176260c3af47c63cf66979ec` inside _openj9-openjdk-jdk9/openj9_ and try again
    - [ ] Use [Nazim's instructions](https://github.com/ualberta-smr/nazim/wiki/Week-28:-27th-November-to-1st-December-2017#steps-to-successfully-run-the-linter-for-openj9) of running BruteClang on OpenJ9 to get the OpenJ9 source file list that is supposed to be processed by _OMRStatistics_
    - [ ] Automate the process of getting this source file list by editing the _OMRStatistics_ build system to automatically get the source file list from the OpenJ9 build system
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