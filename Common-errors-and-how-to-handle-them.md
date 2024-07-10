1. 
```
LLVM ERROR: out of memory
Allocation failed
```
This is likely because of an llvm version mismatch between what CMake specifies i.e., `find_package(LLVM 12.0.0 REQUIRED CONFIG)`, and the version of LLVM you provide when generating smt encodings, i.e., `generate_encodings.py --llvmdir /lib/llvm-14`. Make sure they match. 