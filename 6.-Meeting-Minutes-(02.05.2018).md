Attendees: Samer, Sarah, Xiaoli, Robert, Nazim

Date: Wednesday May 03, 2018

Time: 12:30PM --> 1:10

# Updates
* Recording function calls:
  - Using `CallGraph` class from clang: [bug](https://reviews.llvm.org/D29643) found in clang-3.8 which hinders the correct recording of function calls. Samer tried to locally build the newer version of clang but processing source code with the newer version was very slow. **Nazim suggested making sure to disable debugging options when building clang locally, since debugging options might make the execution of clang slower**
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
		* **uint32_t resolveRelocationType(const TR::StaticRelocation &relocation);**
	* [OMR::ELFRelocationResolver](https://github.com/eclipse/omr/blob/master/compiler/codegen/OMRELFRelocationResolver.hpp#L47):
		* **uint32_t resolveRelocationType(const TR::StaticRelocation &relocation);**

* **ILGeneratorMethodDetails:**
    * [TR::ILGeneratorMethodDetails](https://github.com/eclipse/omr/blob/master/fvtest/compilertest/ilgen/IlGeneratorMethodDetails.hpp#L34):
        * inline TR::IlGeneratorMethodDetails *self();
        * inline const TR::IlGeneratorMethodDetails *self() const;
        * virtual bool isMethodInProgress() const;
        * bool supportsInvalidation();
        * bool sameAs(TR::IlGeneratorMethodDetails & other);
        * **void print(TR\_FrontEnd \*fe, TR::FILE \*file);**
        * inline static TR::IlGeneratorMethodDetails & create(TR::IlGeneratorMethodDetails & target, TR_ResolvedMethod *method);
        * TR::IlVerifier * getIlVerifier();
        * void setIlVerifier(TR::IlVerifier * ilVerifier);
        * IlGeneratorMethodDetails() : _ilVerifier(NULL);
        * virtual ~IlGeneratorMethodDetails();
        * void *operator new(size_t size, TR::IlGeneratorMethodDetails *p);
        * void *operator new(size_t size, TR::IlGeneratorMethodDetails &p);
    * [TestCompiler::IlGeneratorMethodDetails](https://github.com/eclipse/omr/blob/master/fvtest/compilertest/ilgen/TestIlGeneratorMethodDetails.hpp#L53):
        * IlGeneratorMethodDetails() : OMR::IlGeneratorMethodDetailsConnector(),_method(NULL);
        * IlGeneratorMethodDetails(TR::ResolvedMethod *method) : OMR::IlGeneratorMethodDetailsConnector(), _method(method)
        * IlGeneratorMethodDetails(TR_ResolvedMethod *method);
        * TR::ResolvedMethod * getMethod();
        * TR_ResolvedMethod * getResolvedMethod();
        * bool sameAs(TR::IlGeneratorMethodDetails & other, TR_FrontEnd *fe);
        * **void print(TR\_FrontEnd \*fe, TR::FILE \*file);**
        * virtual TR_IlGenerator *getIlGenerator(TR::ResolvedMethodSymbol *methodSymbol, TR_FrontEnd * fe, TR::Compilation *comp, TR::SymbolReferenceTable *symRefTab, bool forceClassLookahead, TR_InlineBlocks *blocksToInline);
    * [OMR::IlGeneratorMethodDetails](https://github.com/eclipse/omr/blob/master/compiler/ilgen/OMRIlGeneratorMethodDetails.hpp#L51):
        * IlGeneratorMethodDetails() : TestCompiler::IlGeneratorMethodDetailsConnector();
        * IlGeneratorMethodDetails(TR::ResolvedMethod *method) : TestCompiler::IlGeneratorMethodDetailsConnector(method);
        * IlGeneratorMethodDetails(TR_ResolvedMethod *method) : TestCompiler::IlGeneratorMethodDetailsConnector(method);