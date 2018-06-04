# General Process
0. Define `OMR_EXTENSION` in [Annotations.hpp](https://github.com/eclipse/omr/blob/master/compiler/infra/Annotations.hpp)
1. Go to header classes and inline comment `OMR_EXTENSIBLE`
2. Add `OMR_API virtual` to the first declaration of the function
3. Remove any `self()` calls
4. Rebuild OMR: run `make omr` in the main omr directory