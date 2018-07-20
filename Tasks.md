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
- [ ] Fix inconsistency in database ([issue #54](https://github.com/samasri/omr/issues/54))
- [ ] Update documentation

# To make an impact on the OMR project
- [x] Draft an issue description and send it to Xiaoli (about changing from static polymorphism to hybrid)
- [x] Virtualize `ELFRelocationResolver`
- [x] Test if OMR will not break (`make useCall` and `make useIncrement`)
- [x] Create PR to my repository with the changes
- [x] Check with Matthew what is his suggestion about `OMR_EXTENSION`
- [x] Edit PR to my repository with the Matthew's suggestion
- [x] Create PR to _eclipse/omr_ Github repo.
- [x] Run OMR on OpenJ9 ([issue #39](https://github.com/samasri/omr/issues/39))
- [x] Update the database with new results about function overrides ([issue #51](https://github.com/samasri/omr/issues/51))
- [x] Make a list of all overriden functions in `CodeGenerator`
- [x] Build OpenJ9 successfully using Docker
- [x] Virtualize functions of `CodeGenerator` that are overridden in OpenJ9 ([issue #52](https://github.com/samasri/omr/issues/52))
- [x] Submit a PR to _github.com/eclipse/omr_
- [x] Fix [typo](https://github.com/eclipse/omr/pull/2639#pullrequestreview-126525068) in PR
- [x] Fix [issue](https://github.com/samasri/omr/issues/53) in [omr PR](https://github.com/eclipse/omr/pull/2639)
- [x] Remove OMR_API macro from the PR
- [x] Make a table: Class Hierarchy | # of functions overridden | # of functions overridden in openj9
- [x] Pick the top 20 classes to virtualize (first 20 classes of the [table](https://github.com/samasri/omr/blob/master/tools/compiler/OMRStatistics/doc/resources/Hierarchies%20Overridden%20Function%20Count%20(OMR%20%2B%20OpenJ9).md))
- [ ] Virtualize all functions in the picked classes
    - [x] Fix OMR PR issue
    - [ ] Fix [openJ9 PR](https://github.com/eclipse/openj9/pull/2087) issue ([samasri/openj9:3](https://github.com/samasri/openj9/issues/3))
    - [ ] Request changing configuration for OpenJ9 PR to build successfully

# Daily task list
- [x] Add out files to Github
- [ ] Add yourself to omr slack
- [ ] Read links on slack
- [ ] Try running Java in JDK8
- [ ] If it crashes, build JDK8 with debugging symbols
- [ ] Try debugging `java -version` when JDK8 crashes (based on Rob's previous debugging on slack)
- [ ] Fix [OpenJ9](https://github.com/eclipse/openj9/pull/2087) PR for it to be legit (remove `OMR_API`)
- [ ] Continue developing ManualVirtualizationHelper
- [ ] Add incremental changes
- [ ] Finish 5 Test Branches (with incremental virtualization)

# Logistics
- [x] Add examples to the issue draft
- [x] Change Foreseen Issues to make it presentable in the issue draft
- [x] Create agenda for new meeting (with visualization)
- [x] Post issue on _eclipse/omr_
- [ ] Apply to FGSR travel funding
- [ ] Register for SPLC
- [ ] Make travel plans for SPLC

# SPLC Paper
- [x] Address [reviews](https://github.com/ualberta-smr/paper-almasri-SPLC/wiki)
- [x] Compute [data](https://github.com/ualberta-smr/paper-almasri-SPLC/wiki/Impact-Section-Data)
- [x] Update impact section
- [x] Find sources for paper and document them [here](https://github.com/ualberta-smr/paper-almasri-SPLC/wiki/Related-Work-Plan)
- [x] Document all (previous) sources in related work section
- [x] Categorize sources to put them in paragraphs
- [x] Rewrite related works section
- [x] Fix data for impact section as suggested by Sarah (for record #2)
- [x] Fix Figure 4 (black and white friendly)
- [x] Address Sarah's comments about paper
    - [x] Check page limit for camera ready
    - [x] Change database (fig 6)
- [x] Ensure that the paper follows the new 2017 [ACM Master article template](https://www.acm.org/publications/proceedings-template)