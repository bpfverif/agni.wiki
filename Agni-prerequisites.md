- No back edges each of the functions `adjust_scalar_min_max_vals` and descendants, `check_cond_jmp_op` and descendants, `reg_bounds_sync` and descedents.
  - This of course means, no loops. 
  - There are some places we can't avoid a back-edge, for example in `tnum_mul`, so we skip `BPF_MUL`. 

- Generally, Agni converts specific verifier functions into SMT formulas (you can also run Agni's llvm-to-smt translator on specific verifier functions.) These functions, should have the following signature `foo(struct bpf_reg_state* reg1, struct bpf_reg_state* reg2, ... )`. That is, functions should take only `struct bpf_reg_state` pointers as arguments. So for example, Agni can easily support `scalar_min_max_and`, `scalar_min_max_xor`, and so on, because they have exactly that signature. However, top-level functions, like `adjust_scalar_min_max_vals` and `check_cond_jmp_op` don't. That's why, we use our own custom wrappers that we inject into `verifier.c`: `adjust_scalar_min_max_vals_wrapper` and `check_cond_jmp_op_wrapper`, that wrap the corresponding functions, but follow the specific signature.  

