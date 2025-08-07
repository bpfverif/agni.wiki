[Official migration instructions](https://llvm.org/docs/OpaquePointers.html#migration-instructions)

- Run a pass to delete unimportant members from `bpf_reg_state`, not related to scalar value tracking in the IR itself. Doing a `Delete-value-and-uses` pass might simplify the IR.

- LLVM extract `adjust_scalar_min_max_vals` and `check_cond_jmp_op` first, then other passes later. 

- Simplify BVTree logic. 
  - `bpf_reg_state` has been pretty stable, we can assume we will always have: `{..., var_off{.value, .mask}, smin_value, smax_value, umin_value, umin_mask, s32_min_value, s32_max_value, u32_min_value, u32_max_value, ...}`
  - when using opqaue pointers, indexing is done offsets into `bpf_reg_state`: e.g.
```
  %byval-temp.sroa.1.0.src_reg.sroa_idx = getelementptr inbounds i8, ptr %src_reg, i64 24
; MemoryUse(1)
  %byval-temp.sroa.1.0.copyload = load i64, ptr %byval-temp.sroa.1.0.src_reg.sroa_idx, align 8
```
or, 
```
%s32_min_value.i2.i = getelementptr inbounds %struct.bpf_reg_state, ptr %dst_reg, i64 0, i32 8
; MemoryUse(2)
  %i.i6.i = load i32, ptr %s32_min_value.i2.i, align 4
```

The need for storing a tree of bitvectors that allows us to "use the same indexing of the GEP" is not valid anymore. 
instead of a tree of bitvectors, we can simplify to an array: `[tnum_value, tnum_mask, smin, smax, umin, umax, s32_min, s32_max, u32_min, u32_max]`
