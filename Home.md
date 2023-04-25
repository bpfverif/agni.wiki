### TODO

- llvm-to-smt
  - directory_name/BPF_OR.smt2
  - directory_name/BPF_OR_32.smt2
  - ...


- remove hardcodes 
  - Do not have "auto" expected as directory name in bpf_encodings/5.9.auto
  - Overarching folder "bpf_encodings" needed or not?  

-Colors for outputs


- output of verification:
  - intermediate progress reports 
```
Verifying BPF_OR ... Done. Bound violated : u64, s64.
Verifying BPF_XOR ... Done. Bound violated : u64.
WF verification complete.
------
Table
------
```