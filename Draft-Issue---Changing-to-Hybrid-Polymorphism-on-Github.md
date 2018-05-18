# Discuss: Changing to Hybrid Polymorphism

## Issues with Current Static Polymorphism Implementation

At the moment, existing OMR functionality is specialized through extending classes in sub-namespaces and overriding functions via static polymorphism. Although this implementation works, it has some consequences:

* To ensure that the function from the most derived class is always used, the `self()` function was introduced. However, for client developers (typically language developers) that are new to OMR, the use of `self()` is not intuitive and hence it affects how approachable the code is.
* When providing client developers with the OMR code, it is not clear which functions are expected, recommended, or even necessary to be overridden in order to connect their project to the library.

## Proposition

Our proposition is to alter the implementation used from purely static polymorphism to hybrid polymorphism:
* Static polymorphism for functions that are intended to be used only in OMR classes.
* Dynamic polymorphism for functions that are intended to be used and extended by client developers in classes outside the OMR namespace (that is: client project namespace, or language namespace).

## Advantages of a hybrid solution

A hybrid solution of static and dynamic polymorphism gives us the following advantages:

* Having a better mechanism to describe the OMR API and extension points (using dynamic polymorphism and the `virtual` keyword). In other words, client developers can easily spot functions that are recommended or necessary to override by searching for `virtual` functions.
* Making the code more approachable by removing the necessity to use `self()` by client developers.
* Having pure virtual functions ensures that client developer implement necessary functions.

## Foreseen issues

* Some functions already use `virtual`. Hence, not only API functions will be using the virtual keyword. Therefore, this is not the ideal way to describe the OMR API. [SN: If we say that having an explicit API is an advantage then say this disadvantage, doesn't that make our argument weak?]

## Main concern I foresee to be raised by the OMR community [Need Sarah/Xiaoli/Rob's input on this]
The main concern that I expect OMR developers to have is whether all functions that are expected to be extended by client developers are ones that are not called frequently. Because if they are called frequently, then virtualizing them will impact the performance.

[SN: I think we need to add a point about this in foreseen issues to be proactive about the argument. We can say that obviously one of the downsides of dynamic polymorphism is the performance overhead. We plan to do two things to make sure the impact is minimal: (1) provide statistics about the number of times each method we virtualize is statically called and (2) check for performance degradations dynamically by running the test suite and comparing the run-time before and after the change. Additionally, more run-time profiling can be done down the line]