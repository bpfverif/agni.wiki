* fail early if `/usr/clang` isn't found using `--llvmdir` in `generate_encodings.py`
* rename `json_offset` to something more meaningful
* consolidate BVTree operations that index into a subTree in llvm-passes/LLVMToSMT/FunctionEncoder.cpp
```
 BVTree *subTreeI;
    BVTree *parentBVTreeI = oldValueBVTreeMap.at(phiArgValI);
    outs() << "[handleLoadFromGEPPtrDerivedFromPhi] "
           << "parentBVTree: " << parentBVTreeI->toString() << "\n";

    if (GEPMapIndices->size() == 1) {
      int idx = GEPMapIndices->at(0);
      subTreeI = parentBVTreeI->getSubTree(idx);
    } else if (GEPMapIndices->size() == 2) {
      int idx0 = GEPMapIndices->at(0);
      int idx1 = GEPMapIndices->at(1);
      subTreeI = parentBVTreeI->getSubTree(idx0)->getSubTree(idx1);
    } else {
      throw std::runtime_error("Unexpected GEPMapIndices size\n");
    }
```
* Add tests for phi-on-pointers, select-on-pointers. 