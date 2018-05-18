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

* Some functions already use `virtual`. Hence, not only API functions will be using the virtual keyword. Therefore, this is not the ideal way to describe the OMR API however it is still better than no documentation at all. **[Sarah: If we say that having an explicit API is an advantage then say this disadvantage, doesn't that make our argument weak?] [Samer: I tried to change the wording a bit, however this is a consequence we cannot change. not sure what can we do about that]**

* One trade-off of dynamic polymorphism is the performance overhead. In order to mitigate that, we will be doing the following:
    * Check for performance degradation dynamically by running the benchmarks and comparing the run-time before and after the change. Additionally, more run-time profiling can be done down the line.
    * Provide statistics about the number of times each method we virtualize is statically called; and hence will not be virtualizing functions if they are called multiple times. **[Samer: an argument here might be: "what if one function that is supposed to be part of the API is called frequently? You will not be able to virtualize that and hence the API will not be all marked by `virtual`". I think that is a trade-off we have because there has been no documentation in OMR about the API functions. So we cannot obtain a list of functions that are supposed to be the API and make sure that all these functions are not called frequeuntly before. Hence, we have to start the process and evaluate the functions one class at a time.]**