# General Process
1. Go to header classes and inline comment `OMR_EXTENSIBLE`
2. Add `virtual` to the first declaration of the function
3. Remove any `self()` calls
4. Rebuild project to make sure its compiling correctly