### TODO

- llvm-to-smt
  - directory_name/BPF_OR.smt2
  - directory_name/BPF_OR_32.smt2
  - ...


- remove hardcodes 
  - Do not have "auto" expected as directory name in bpf_encodings/5.9.auto
  - Overarching folder "bpf_encodings" needed or not?  

- Colors for outputs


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

- fix table generation for SRO
  - e.g. 5.9, BPF_OR, bounds violated:  ['unsigned_32', 'signed_32'], but table says:

    `BPF_OR   |   ✘    |  ✘  |  ✘  |  ✘   |  ✓  |  ✓  |          22.22`

- For synthesis output is: 
```
Synthesized BPF_OR_32 (u64). Instruction sequence: BPF_OR
Synthesized BPF_XOR_32 (u64). Instruction sequence: BPF_XOR
...
Synthesized BPF_XOR_32 (u32). Instruction sequence: BPF_JLE, BPF_XOR
```

- Qemu:
  - running 5.9
  - contain an example of bpf_sub violation + some others
  - make them read bounds violation