
From a7fe12b88594377c2e38905a889a06c12ef19781 Mon Sep 17 00:00:00 2001
From: Harishankar Vishwanathan <harishankar.vishwanathan@rutgers.edu>
Date: Wed, 13 Mar 2024 19:51:57 -0400
Subject: Remove loop from regs_refine_cond_op

---
 kernel/bpf/verifier.c | 21 ++++++++++++---------
 1 file changed, 12 insertions(+), 9 deletions(-)

diff --git a/kernel/bpf/verifier.c b/kernel/bpf/verifier.c
index ddea9567f..f02a3cb21 100644
--- a/kernel/bpf/verifier.c
+++ b/kernel/bpf/verifier.c
@@ -14412,7 +14412,6 @@ static void regs_refine_cond_op(struct bpf_reg_state *reg1, struct bpf_reg_state
 	struct tnum t;
 	u64 val;
 
-again:
 	switch (opcode) {
 	case BPF_JEQ:
 		if (is_jmp32) {
@@ -14519,6 +14518,9 @@ static void regs_refine_cond_op(struct bpf_reg_state *reg1, struct bpf_reg_state
 			reg1->var_off = tnum_and(reg1->var_off, tnum_const(~val));
 		}
 		break;
+	case BPF_JGE:
+		opcode = flip_opcode(opcode);
+		swap(reg1, reg2);
 	case BPF_JLE:
 		if (is_jmp32) {
 			reg1->u32_max_value = min(reg1->u32_max_value, reg2->u32_max_value);
@@ -14528,6 +14530,9 @@ static void regs_refine_cond_op(struct bpf_reg_state *reg1, struct bpf_reg_state
 			reg2->umin_value = max(reg1->umin_value, reg2->umin_value);
 		}
 		break;
+	case BPF_JGT:
+		opcode = flip_opcode(opcode);
+		swap(reg1, reg2);
 	case BPF_JLT:
 		if (is_jmp32) {
 			reg1->u32_max_value = min(reg1->u32_max_value, reg2->u32_max_value - 1);
@@ -14537,6 +14542,9 @@ static void regs_refine_cond_op(struct bpf_reg_state *reg1, struct bpf_reg_state
 			reg2->umin_value = max(reg1->umin_value + 1, reg2->umin_value);
 		}
 		break;
+	case BPF_JSGE:
+		opcode = flip_opcode(opcode);
+		swap(reg1, reg2);
 	case BPF_JSLE:
 		if (is_jmp32) {
 			reg1->s32_max_value = min(reg1->s32_max_value, reg2->s32_max_value);
@@ -14546,6 +14554,9 @@ static void regs_refine_cond_op(struct bpf_reg_state *reg1, struct bpf_reg_state
 			reg2->smin_value = max(reg1->smin_value, reg2->smin_value);
 		}
 		break;
+	case BPF_JSGT:
+		opcode = flip_opcode(opcode);
+		swap(reg1, reg2);
 	case BPF_JSLT:
 		if (is_jmp32) {
 			reg1->s32_max_value = min(reg1->s32_max_value, reg2->s32_max_value - 1);
@@ -14555,14 +14566,6 @@ static void regs_refine_cond_op(struct bpf_reg_state *reg1, struct bpf_reg_state
 			reg2->smin_value = max(reg1->smin_value + 1, reg2->smin_value);
 		}
 		break;
-	case BPF_JGE:
-	case BPF_JGT:
-	case BPF_JSGE:
-	case BPF_JSGT:
-		/* just reuse LE/LT logic above */
-		opcode = flip_opcode(opcode);
-		swap(reg1, reg2);
-		goto again;
 	default:
 		return;
 	}
-- 
2.40.1

```