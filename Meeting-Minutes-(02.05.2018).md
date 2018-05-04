Attendees: Samer, Sarah, Xiaoli, Robert, Nazim

Date: Wednesday May 03, 2018

Time: 12:30PM --> 1:10

# Updates
* Recording function calls:
  - Using `CallGraph` class from clang: [bug](https://reviews.llvm.org/D29643) found in clang-3.8 which hinders the correct recording of function calls. Samer tried to locally build the newer version of clang but processing source code with the newer version was very slow. ### ## # **Nazim suggested making sure to disable debugging options when building clang locally, since debugging options might make the execution of clang slower**
  - Using `RecursiveASTVisitor`class: It is inefficient to continue with that path. More info in [Github issue](https://github.com/samasri/omr/issues/46)

* Since recording function calls was not done successfully, Samer searched manually for a function that is only called once in its class and suggested virtualizing it. However, it was pointed out that we will need to virtualize all functions in one class and hence we cannot consider only one function that is called the least; but we need to consider a class whose functions calls in total are the least. For now, in order to try virtualizing something, Samer will look into classes with least amount of functions in the whole hierarchy and suggest virtualizing those.

* Since this is a first attempt of virtualizing hierarchies, we will not be virtualizing hierarchies that are used a lot. Xiaoli gave example hierarchies (out of the top of her head) that should not be virtualized due to them being a core part of OMR: `Codegen`, `Symbol`, and `Node`

# Steps to successfully virtualize a function
1. Find `OMR_EXTENSIBLE` class with whose functions has the least amount of function calls
2. Virtualize all functions in picked class (add `virtual` and remove `self`)
3. Integrating the changes to the project:
    1. CI tests are performed
    2. Developer tests are performed to make sure no parts of the library got broken
    3. Performance tests are performed to measure impact

# Status of virtualizing the function
## Candidate classes:
* **ELFRelocationResolver:**
	* [TR::ELFRelocationResolver](https://github.com/eclipse/omr/blob/master/compiler/codegen/ELFRelocationResolver.hpp#L36):
		* no functions
	* [OMR::X86::AMD64::ELFRelocationResolver](https://github.com/eclipse/omr/blob/master/compiler/x/amd64/codegen/OMRELFRelocationResolver.hpp#L46):
		* uint32_t resolveRelocationType(const TR::StaticRelocation &relocation);
	* [OMR::ELFRelocationResolver](https://github.com/eclipse/omr/blob/master/compiler/codegen/OMRELFRelocationResolver.hpp#L47):
		* uint32_t resolveRelocationType(const TR::StaticRelocation &relocation);

* **VMMethodEnv:**
	* [TR::VMMethodEnv](https://github.com/eclipse/omr/blob/master/compiler/env/VMMethodEnv.hpp#L31):
		* no functions
	* [OMR::VMMethodEnv](https://github.com/eclipse/omr/blob/master/compiler/env/OMRVMMethodEnv.hpp#L42):
		* bool hasBackwardBranches(TR_OpaqueMethodBlock *method)
		* bool isCompiledMethod(TR_OpaqueMethodBlock *method)
		* uintptr_t startPC(TR_OpaqueMethodBlock *method)

* **IlGenRequest:**
	* [TR::IlGenRequest](https://github.com/eclipse/omr/blob/master/compiler/ilgen/IlGenRequest.hpp#L40):
		* no functions
	* [OMR::IlGenRequest](https://github.com/eclipse/omr/blob/master/compiler/ilgen/OMRIlGenRequest.hpp#L56):
		* virtual TR_IlGenerator *getIlGenerator(TR::ResolvedMethodSymbol *methodSymbol,TR_FrontEnd *fe,TR::Compilation *comp,TR::SymbolReferenceTable *symRefTab) = 0;
		* virtual void print(TR_FrontEnd *fe, TR::FILE *file, const char *suffix) = 0;
		* TR::IlGeneratorMethodDetails & details();
		* IlGenRequest(TR::IlGeneratorMethodDetails & methodDetails) : _methodDetails(methodDetails);