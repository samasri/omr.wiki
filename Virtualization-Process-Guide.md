# General Process
1. Go to header classes and inline comment `OMR_EXTENSIBLE`
2. Add `virtual` to the first declaration of the function
3. Remove any `self()` calls in the source code for that hierarchy:
    * First, we find the source files that are needed. By OMR's conventions, we can do that by running `find . -name *[hierarchy_name]*` (replace `[hierarchy_name]` with the hierarchy name, keep the stars).
    * This can happen by running: `sed -i 's/self()->//g'` on all source files found in the previous command (some of these files might need to be manually filtered out).
    * Manual checks are necessary to make sure that the build works. For example, removing `self()` can end in sentences such as: `TR::Compilation *comp = comp();`. A function and a variable cannot have the same name in C++. This example case can be detected by running `grep -rE "([a-z]+) = \1\(\);"` on the source code.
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
```
compiler/codegen/<ClassName>.hpp
compiler/codegen/OMR<ClassName>.hpp
compiler/x/codegen/OMR<ClassName>.hpp
compiler/x/amd64/codegen/OMR<ClassName>.hpp
compiler/x/i386/codegen/OMR<ClassName>.hpp
compiler/p/codegen/OMR<ClassName>.hpp
compiler/z/codegen/OMR<ClassName>.hpp
fvtest/compilertest/codegen/<ClassName>.hpp
fvtest/compilertest/codegen/Test<ClassName>.hpp
fvtest/compilertest/x/codegen/Test<ClassName>.hpp
fvtest/compilertest/z/codegen/Test<ClassName>.hpp
fvtest/compilertest/p/codegen/Test<ClassName>.hpp
```

## In OpenJ9 project
```
runtime/compiler/codegen/<ClassName>.hpp
runtime/compiler/codegen/J9<ClassName>.hpp
runtime/compiler/x/codegen/J9<ClassName>.hpp
runtime/compiler/x/amd64/codegen/J9<ClassName>.hpp
runtime/compiler/x/i386/codegen/J9<ClassName>.hpp
runtime/compiler/p/codegen/J9<ClassName>.hpp
runtime/compiler/z/codegen/J9<ClassName>.hpp
```