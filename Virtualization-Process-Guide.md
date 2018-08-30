# General Process
1. Go to header classes and inline comment `OMR_EXTENSIBLE`
2. Add `virtual` to the first declaration of the function
3. Remove any `self()` calls
4. Rebuild project to make sure its compiling correctly

# Using Manual Virtualization Helper (MVH)
1. Go to header classes and inline comment `OMR_EXTENSIBLE`
2. Run MVH
    1. Set omr and openj9 source paths in the MVH makefile
    2. Run query in database and set the path for the output file in the MVH makefile
    3. Run MVH using `make`
3. Check _ignored_ output file, and add `virtual` to the function signatures found there
4. Rebuild project to make sure its compiling correctly

# Files where `OMR_EXTENSIBLE` should be commented
## In OMR project
* compiler/codegen/CodeGenerator.hpp
* compiler/codegen/OMRCodeGenerator.hpp
* compiler/x/codegen/OMRCodeGenerator.hpp
* compiler/x/amd64/codegen/OMRCodeGenerator.hpp
* compiler/x/i386/codegen/OMRCodeGenerator.hpp
* compiler/p/codegen/OMRCodeGenerator.hpp
* compiler/z/codegen/OMRCodeGenerator.hpp
* fvtest/compilertest/codegen/CodeGenerator.hpp
* fvtest/compilertest/codegen/TestCodeGenerator.hpp

## In OpenJ9 project
* runtime/compiler/codegen/CodeGenerator.hpp
* runtime/compiler/codegen/J9CodeGenerator.hpp
* runtime/compiler/x/codegen/J9CodeGenerator.hpp
* runtime/compiler/x/amd64/codegen/J9CodeGenerator.hpp
* runtime/compiler/x/i386/codegen/J9CodeGenerator.hpp
* runtime/compiler/p/codegen/J9CodeGenerator.hpp
* runtime/compiler/z/codegen/J9CodeGenerator.hpp