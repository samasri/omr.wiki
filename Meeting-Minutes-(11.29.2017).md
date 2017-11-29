Attendees: Sarah, Samer, Nazim, Shelly, Rob

Date: Wednesday November 29, 2017

Time: 12:30PM --> 1:10PM

# Discussion
* Assumption for not having multiple parents is wrong: Check out `class ResolvedMethod` in _omr/jitbuilder/compile/Method.hpp_
* Trade-offs between having all possible override records in the output csv versus having only significant one. The first is deterministic but a bit hard to read.

# Action points
* Samer: Run OMRStatistics on all source files, produce output, and push it to Github
* Samer: Change algorithm to handle multiple parents (this will be added to the _Future Steps_ section in the docs)
* Shelly & Rob: Decide if we need to have all override records in the table or only significant ones.
* Shelly & Rob: Decide if we should have output to make a UML also (in addition to the CSV output we already have)
* Nazim: Specify different home directories for BruteClang to run from, for `jitbuilder` and `testcompiler` starting with use of environment variables
* Nazim: Modify current BruteClang documentation for BruteClang-3.8
* Nazim: (future work) Using CMake to generate config files for BruteClang