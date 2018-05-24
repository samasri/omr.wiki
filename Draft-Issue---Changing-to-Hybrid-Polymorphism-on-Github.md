# Discuss: Changing to Hybrid Polymorphism

## Issues with Current Static Polymorphism Implementation

At the moment, existing Eclipse OMR functionality is specialized through extending classes in sub-namespaces and overriding functions via static polymorphism. Although this implementation works, it has some undesirable consequences:

* To ensure that the function from the most derived class is always used, the `self()` function was introduced and required for functional correctness. However, for OMR downstream project consumers (typically language developers) who are new to OMR, the use of `self()` is not obvious, and affects OMR's consumability.
* For language developers using the OMR code, it is not clear to them which functions are expected, recommended, or even necessary to override in order to connect their project to OMR.

## Proposition

Our proposition is to alter the implementation used from purely static polymorphism to hybrid polymorphism:
* Static polymorphism for functions that are intended to be used only within the OMR project namespace.
* Dynamic polymorphism for functions that are intended to be used and extended by client developers in classes outside the OMR project namespace (that is: client project namespace, or language namespace). 
* We also propose adding the macro `OMR_EXTENSION` to the virtualized API functions: `virtual OMR_EXTENSION void extensibleFunction();`. Right now, this macro would be defined to nothing and thus has no use. However, this gives the flexibility for OMR and language developers to change the definition of this macro to things like (1) `__attribute__((annotate("OMR_Extensible")))`, which can then be used by static analysis to do special processing/analysis of these API functions or (2) `final` to prevent further downstream extensions of the function.

## Advantages of the proposed solution

A hybrid solution of static and dynamic polymorphism gives us the following advantages:

* Having a better mechanism to describe the OMR API and extension points (using `OMR_EXTENSION`). In other words, client developers can easily spot functions that are recommended or necessary to override by searching for `OMR_EXTENSION` functions.
* Making the code more approachable by removing the necessity to use `self()` by client developers.
* Having pure virtual functions ensure that client developers implement necessary functions.
* Documenting all API functions in OMR, which has not been done so far.

## Foreseen issues

* One trade-off of dynamic polymorphism is the performance overhead. In order to mitigate that, we will checking for performance degradation dynamically by running the benchmarks and comparing the run-time before and after the change. Additionally, more run-time profiling can be done down the line.

* Having functions that are supposed to be part of the API but are called frequently enough to impact performance. The current hypothesis is that there are no such functions. We believe that this is an important experiment to find such functions.

# Example
Example 1 (practical): I forked Eclipse OMR [here](https://github.com/samasri/omr/) and created a [PR](https://github.com/samasri/omr/pull/50) to virtualize a small class `ELFRelocationResolver` in order to show how the process of virtualization would happen.

Example 2 (theoretical): Consider 2 functions in `OMR::CodeGenerator`: `lowerTreesPreTreeTopVisit(TR::TreeTop *,vcount_t)` and `trStackMemory()`. The former is overridden in OpenJ9 and is part of the API we would like to highlight for client developers whereas the latter is not. Hence, the virtualization steps in that case would be the following:

0. [This happens only once] Define `OMR_EXTENSION` in (Annotations.hpp)[https://github.com/eclipse/omr/blob/master/compiler/infra/Annotations.hpp#L76]
1. Comment `OMR_EXTENSIBLE` in [`OMR::CodeGenerator`](https://github.com/eclipse/omr/blob/master/compiler/codegen/OMRCodeGenerator.hpp#L242), [`OMR::X86::CodeGenerator`](https://github.com/eclipse/omr/blob/master/compiler/x/codegen/OMRCodeGenerator.hpp#L272), [`OMR::X86::AMD64::CodeGenerator`](https://github.com/eclipse/omr/blob/master/compiler/x/amd64/codegen/OMRCodeGenerator.hpp#L53), [`J9::CodeGenerator`](https://github.com/eclipse/openj9/blob/master/runtime/compiler/trj9/codegen/J9CodeGenerator.hpp#L60), and [`TR::CodeGenerator`](https://github.com/eclipse/openj9/blob/master/runtime/compiler/trj9/codegen/CodeGenerator.hpp#L30)
2. Add `virtual OMR_EXTENSION` in the [definition of `OMR::CodeGenerator::lowerTreesPreTreeTopVisit(TR::TreeTop *,vcount_t)`](https://github.com/eclipse/omr/blob/master/compiler/codegen/OMRCodeGenerator.hpp#L292) (but not in [`OMR::CodeGenerator::trStackMemory()`](https://github.com/eclipse/omr/blob/master/compiler/codegen/OMRCodeGenerator.hpp#L273) since it is not part of the API)
3. Remove all `self()` calls of the virtualized function(`lowerTreesPreTreeTopVisit`). In OMR and OpenJ9, `lowerTreesPreTreeTopVisit` is only called once, [here](https://github.com/eclipse/omr/blob/master/compiler/codegen/OMRCodeGenerator.cpp#L370).