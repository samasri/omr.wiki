# Relationship between Clang and LLVM
Clang is the front end of LLVM tool chain ("clang" C Language Family Frontend for LLVM). Every Compiler has three parts:
1. Front end (lexical analysis, parsing)
2. Optimizer (Optimizing abstract syntax tree)
3. Back end (machine code generation)

* Front end (Clang) takes the source code and generates abstract syntax tree (LLVM IR).
* Optimizer takes the LLVM IR and generates more optimized code using dead code elimination, constant propagation and other techniques (Optimizing compiler).
* The back end takes optimized IR and generates machine code specific to CPU (X86, PowerPC, ARM).

# Order of commands for clang
After investigating the clang source code, I was able to come up with the below visualization of what functions are visited, starting from _cc1\_main_, when trying to `#include` a file in the source code. The objective was to study how `#include` directives are processed in clang, trying to control the files included programmatically from inside clang, instead of by adding `#include` directives to the source files.
![Order of commands for clang](https://github.com/samasri/omr/blob/master/tools/compiler/OMRStatistics/doc/resources/Clang%20-%20Order%20of%20Commands.png)

# How to add an `#include` file programmatically
After figuring out the order of commands, I was able to use `LookupFile()` in `HandleIncludeDirective()` ([here](https://github.com/llvm-mirror/clang/blob/b2feff83250602c95a2547927d84e1b1adeab367/lib/Lex/PPDirectives.cpp#L1704)) to include a new file to the include stack (without adding the `#include` directive in the source code). I did that by adding the 3 following lines to `HandleIncludeDirective()`:
```c++
const FileEntry *File2 = LookupFile(FilenameLoc, "2.hpp",isAngled, LookupFrom, LookupFromFile, CurDir,Callbacks ? &SearchPath : nullptr, Callbacks ? &RelativePath : nullptr,&SuggestedModule, &IsMapped);
FileID FID2 = SourceMgr.createFileID(File2, IncludePos, FileCharacter);
EnterSourceFile(FID2, CurDir, FilenameTok.getLocation())
```

# Understanding how tokens are processed in clang
Knowing that tokens were processed by `Preprocessor::Lex()` in clang, I wanted to know which function is calling `Preprocessor::Lex()` in order to understand where these tokens are stored and how they are processed. 

After doing multiple experiments on the clang source code, I realized that tokens are not completely harnessed from the source code and then processed (push model). Instead, clang implements the pull model, where tokens are only lexed when needed in the AST. This was demonstrated to me since `Preprocessor::Lex()` is called from different functions that are used to parse the AST.
