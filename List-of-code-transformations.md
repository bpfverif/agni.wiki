## pre-llvm pass transformations (in C):

### tnum.c

1. `fls()` and `fls64()` are converted to some llvm intrinsics by clang when default compilation flags are used. Use an alternate implementation of `fls()` and `fls64()` from [here](https://elixir.bootlin.com/linux/latest/source/include/asm-generic/bitops/__fls.h#L13). 

2. mark_reg_known_memset_remove, mark_reg_unknown_memset_remove
`mark_reg_known()` (resp. `mark_reg_unknown()`) uses `memset` to set (resp. clear) bpf_reg_state fields to some defaults (resp. 0). We don't need this in the llvm IR. 

3. insert alu wrapper

4. insert jump wrapper

by llvm transformation passes: