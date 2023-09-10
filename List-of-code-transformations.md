## pre-llvm pass transformations (in C):

### tnum.c

1. `fls()` and `fls64()` are converted to some llvm intrinsics by clang when default compilation flags are used. Use an alternate implementation of `fls()` and `fls64()` from [here](https://elixir.bootlin.com/linux/latest/source/include/asm-generic/bitops/__fls.h#L13). 

2. `mark_reg_known()` (resp. `mark_reg_unknown()`) uses `memset` to set (resp. clear) bpf_reg_state fields to some defaults (resp. 0). We don't need this in the llvm IR. 

3. insert alu wrapper
A function like so is injected for each alu bpf instruction: 
```
void adjust_scalar_min_max_vals_BPF_AND(struct bpf_reg_state *dst_reg,
					struct bpf_reg_state *src_reg)
{{
	struct bpf_verifier_env env;
	struct bpf_insn insn = BPF_ALU64_REG(BPF_AND, BPF_REG_1, BPF_REG_2);
	dst_reg->type = SCALAR_VALUE;
	src_reg->type = SCALAR_VALUE;

	adjust_scalar_min_max_vals(&env, &insn, dst_reg, *src_reg);

}}
```

4. insert jump wrapper

by llvm transformation passes: