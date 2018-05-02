Bug report: https://reviews.llvm.org/D29643
# Background
## How CallGraphs are tracked in Clang
In order to get the function calls from the plugin, a `CallGraph` object (that extends `RecursiveASTVisitor`) is created and ran over the the declarations. This happens by passing the translation unit declaration to the CallGraph instance we created:
```
CallGraph cg;
cg.addToCallGraph(Context.getTranslationUnitDecl());
```
At that point, the graph instance would contain multiple `CallGraphNode`, each representing a receiver function and pointing to all CallGraphNodes that represent callee functions. Hence, CallGraphNodes can represent functions that are callers, receivers, or both.

## How CallGraph information printed for this page
Every CallGraphNode is visited and printed as a "caller" (which is a receiver) and every node whom the caller CallGraphNode is pointing to is printed on a new line, indented, as a callee. After that for each caller/callee recorded, the location of both (caller and callee) are printed respectively.

# Observed bug
When running [the plugin](https://github.com/samasri/omr/tree/master/tools/compiler/OMRStatistics/doc/resources/Reproduce%20Bug%20-%2022.04.2018) (edited so that visits the function calls of the target source code and print the caller and receiver of each call) on the code below, an unexpected output is generated.
## Input Source Code
```
namespace OMR {
	class X {
	public:
		int a() {
			return 0;
		}
		int b() {
			return 1;
		}
	};
	
	namespace X86 {
		class X : public OMR::X {
		public:
			int a() {
				return 1;
			}
		};
	}
	
	namespace Power {
		class X : public OMR::X {
		public:
			int a() {
				return 2;
			}
		};
	}
	
	namespace Z {
		class X : public OMR::X {
		public:
			int a() {
				this->a();
				return 3;
			}
		};
	}
}

namespace TR {
	class X : public OMR::X86::X {
		
	};
}
```
## Output
The following output is produced, which is what is expected.
```
Caller: OMR::X::b
        Callee: OMR::X::a
Caller: OMR::Power::X::a
Caller: OMR::Z::X::a
Caller: OMR::X86::X::a
Caller: OMR::X::a
--------------------
OMR::X::b --> OMR::X::a
        tests/input/MemberFunc.cpp:9:3
        tests/input/MemberFunc.cpp:6:3

```
Due to the way the information is extracted from the plugin (explained in the background section), some potential receivers of function calls are printed (even though there does not exist an actual call for them to receive).
## Edited Input
However, when changing the implementation of function `OMR::X::b()` the header to putting it separately, any function call in that function is printed twice. This means that the function calls inside `OMR::X::b()` are being called twice. The edited input is below:
```
namespace OMR {
	class X {
	public:
		int a() {
			return 0;
		}
		int b();
	};
	
	namespace X86 {
		class X : public OMR::X {
		public:
			int a() {
				return 1;
			}
		};
	}
	
	namespace Power {
		class X : public OMR::X {
		public:
			int a() {
				return 2;
			}
		};
	}
	
	namespace Z {
		class X : public OMR::X {
		public:
			int a() {
				return 3;
			}
		};
	}
}

namespace TR {
	class X : public OMR::X86::X {
		
	};
}

int OMR::X::b() {
	this->a();
	return 1;
}
```
# Unexpected output
```
Caller: OMR::X::a
Caller: OMR::Power::X::a
Caller: OMR::X::b
        Callee: OMR::X::a
        Callee: OMR::X::a
Caller: OMR::Z::X::a
Caller: OMR::X86::X::a
--------------------
OMR::X::b --> OMR::X::a
        tests/input/MemberFunc.cpp:9:3
        tests/input/MemberFunc.cpp:6:3
OMR::X::b --> OMR::X::a
        tests/input/MemberFunc.cpp:9:3
        tests/input/MemberFunc.cpp:6:3
```