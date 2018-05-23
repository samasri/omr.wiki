Attendees: Samer, Nazim, Shelly, Rob

Date: Thursday February 23, 2018

Time: 1:30PM --> 1:50PM

# Discussion
* Updates were given about OMRStatistics development
    - `make produceVisualizations` now runs the tool on all architectures in OMR, trims the results (removing duplicates), copies the resulting outputs to the right visualization directories, runs the right scripts to produce the visualizations.
    - Overrides visualization incompatibility with Google Chrome was discussed, Shelly said she is okay with viewing the visualizations on Firefox.
    - Function CSV files now contains _isImplicit_ and _isVirtual_.
    - Visualizations:
        - Green functions are virtual ones
        - Red functions are implicit ones. They are initially hidden, but a button exists to show them when needed.
        - Virtual implicit functions appear as virtual. In other words, the virtual property takes precedence over the implicit one. So when a function is virtual and implicit, it inherits the properties of a virtual one.
    - _isExtensible_ field is added to the hierarchy output as the first field of the CSV. The second field is the arrow separated hierarchy that was used before.
    - pdf visualization of hierarchy was presented. Samer and Sarah are working on a more elegant way to visualize hierarchies (since putting all the hierarchies on the same pdf file is not very easy on the eye at the first glance).
* How is the tool expected to be used: The idea of using OMRStatistics as a command line tool is still valid, however it is not a priority for now. The initial proposition concerning this issue:
    - If a class name is provided to the tool via the command line parameters: the tool is expected to show which hierarchies this class appears in.
* IBM Developer team's benefits from using the tool:
    - It came into the team's attention that it is a better idea to look at each hierarchy at a time and decide if the polymorphism should be static or dynamic; instead of looking at the problem for the whole OMR project as one.
    - It became easier to prove to developers and senior team leaders that the change from static to dynamic polymorphism is needed when using the proofs provided by this tool.
    - It became easier to find data about a specific function or class as part of the whole project.
* Shelly's questions were confirmed and discussed:
    - How many classes do we have in total in OMR and OpenJ9?
    - How many were made into extensible classes?
    - How many methods on average were overridden in a given extensible class? 
    - What is the average length of a typical class hierarchy?
* Database: the following schema was proposed and accepted. 

![Schema](https://github.com/samasri/omr/blob/master/tools/compiler/OMRStatistics/doc/resources/Database.png)

The concern in the above schema was about the _Hierarchy_ table. In order to maintain all the relations, the table should contain a one to one relation between every child and parent class. In that case, writing the queries that would use this table to reconstruct the hierarchies would be challenging.

# Action plan
* Samer: Think of a convention for virtual implicit functions.