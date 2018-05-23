# General Process
0. Define `OMR_EXTENSION` in [Annotations.hpp](https://github.com/eclipse/omr/blob/master/compiler/infra/Annotations.hpp)
1. Go to header classes and inline comment `OMR_EXTENSIBLE`
2. Add `virtual OMR_EXTENSION` to the right functions
3. Remove any `self()` calls
4. Rebuild OMR: run `make omr` in the main omr directory

# ELFRelocationResolver
1. Removed `OMR_EXTENSIBLE` from:
    - [TR::ELFRelocationResolver](https://github.com/eclipse/omr/blob/master/compiler/codegen/ELFRelocationResolver.hpp#L36)
    - [OMR::X86::AMD64::ELFRelocationResolver](https://github.com/eclipse/omr/blob/master/compiler/x/amd64/codegen/OMRELFRelocationResolver.hpp#L46)
    - [OMR::ELFRelocationResolver](https://github.com/eclipse/omr/blob/master/compiler/codegen/OMRELFRelocationResolver.hpp#L47)
2. Added virtual in the overridden function in OMR:
    - [OMR::ELFRelocationResolver::resolveRelocationType(const TR::StaticRelocation)](https://github.com/eclipse/omr/blob/master/compiler/codegen/OMRELFRelocationResolver.hpp#L56)
3. No `self()` calls found
4. Testing: I added a print statement to make sure that the class still works after virtualization and it did. The print statement (`printf("PASSING HERE\n\n");`) was added in [OMR::ELFRelocationResolver::resolveRelocationType (before calling TR_ALLOC)](https://github.com/eclipse/omr/blob/master/compiler/codegen/OMRELFRelocationResolver.cpp#L30)