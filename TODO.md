* Fail early if `/usr/clang` isn't found using `--llvmdir` in `generate_encodings.py`
* Rename `json_offset` to something more meaningful
* Consolidate BVTree operations that index into a subTree in `llvm-passes/LLVMToSMT/FunctionEncoder.cpp` into a single function
* Add tests for phi-on-pointers, select-on-pointers. 