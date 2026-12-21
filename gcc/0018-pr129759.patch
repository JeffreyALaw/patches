diff --git a/gcc/config/riscv/riscv.cc b/gcc/config/riscv/riscv.cc
index bcf6fbe9a866..13be13f429e7 100644
--- a/gcc/config/riscv/riscv.cc
+++ b/gcc/config/riscv/riscv.cc
@@ -6033,11 +6033,13 @@ riscv_int_order_operand_ok_p (enum rtx_code code, rtx cmp1)
 
 static bool
 riscv_canonicalize_int_order_test (enum rtx_code *code, rtx *cmp1,
-				   machine_mode mode)
+				   machine_mode mode, int inverted)
 {
   HOST_WIDE_INT plus_one;
 
-  if (riscv_int_order_operand_ok_p (*code, *cmp1))
+  if (!(CONST_INT_P (*cmp1)
+        && riscv_integer_cost (INTVAL (*cmp1), true))
+      && riscv_int_order_operand_ok_p (*code, *cmp1))
     return true;
 
   if (CONST_INT_P (*cmp1))
@@ -6045,7 +6047,10 @@ riscv_canonicalize_int_order_test (enum rtx_code *code, rtx *cmp1,
       {
       case LE:
 	plus_one = trunc_int_for_mode (UINTVAL (*cmp1) + 1, mode);
-	if (INTVAL (*cmp1) < plus_one)
+	if (INTVAL (*cmp1) < plus_one
+	    && (!inverted 
+		|| (riscv_integer_cost (INTVAL (*cmp1), true)
+		    >= riscv_integer_cost (plus_one, true))))
 	  {
 	    *code = LT;
 	    *cmp1 = force_reg (mode, GEN_INT (plus_one));
@@ -6055,7 +6060,10 @@ riscv_canonicalize_int_order_test (enum rtx_code *code, rtx *cmp1,
 
       case LEU:
 	plus_one = trunc_int_for_mode (UINTVAL (*cmp1) + 1, mode);
-	if (plus_one != 0)
+	if (plus_one != 0
+	    && (!inverted
+		|| (riscv_integer_cost (UINTVAL (*cmp1), true)
+		    > riscv_integer_cost (plus_one, true))))
 	  {
 	    *code = LTU;
 	    *cmp1 = force_reg (mode, GEN_INT (plus_one));
@@ -6135,12 +6143,12 @@ riscv_emit_int_order_test (enum rtx_code code, bool *invert_ptr,
      If not, try doing the same for the inverse operation.  If that also
      fails, force CMP1 into a register and try again.  */
   mode = GET_MODE (cmp0);
-  if (riscv_canonicalize_int_order_test (&code, &cmp1, mode))
+  if (riscv_canonicalize_int_order_test (&code, &cmp1, mode, false))
     riscv_emit_binary (code, target, cmp0, cmp1);
   else
     {
       enum rtx_code inv_code = reverse_condition (code);
-      if (!riscv_canonicalize_int_order_test (&inv_code, &cmp1, mode))
+      if (!riscv_canonicalize_int_order_test (&inv_code, &cmp1, mode, true))
 	{
 	  cmp1 = force_reg (mode, cmp1);
 	  riscv_emit_int_order_test (code, invert_ptr, target, cmp0, cmp1);
@@ -6424,7 +6432,10 @@ riscv_expand_int_scc (rtx target, enum rtx_code code, rtx op0, rtx op1, bool *in
   else
     t = target;
 
-  if (code == EQ || code == NE)
+  /* Special case for NE testing with -1.  */
+  if (code == NE && op1 == constm1_rtx)
+    riscv_emit_binary (LTU, t, op0, op1);
+  else if (code == EQ || code == NE)
     {
       rtx zie = riscv_zero_if_equal (op0, op1);
       riscv_emit_binary (code, t, zie, const0_rtx);
diff --git a/gcc/testsuite/gcc.target/riscv/pr129759.c b/gcc/testsuite/gcc.target/riscv/pr129759.c
new file mode 100644
index 000000000000..63ab476c92a1
--- /dev/null
+++ b/gcc/testsuite/gcc.target/riscv/pr129759.c
@@ -0,0 +1,512 @@
+/* { dg-do compile { target { riscv64*-*-* } } } */
+/* { dg-options "-O2 -march=rv64gcbv_zicond -mabi=lp64d" } */
+/* { dg-skip-if "" { *-*-* } { "-O0" "-O1" "-O3" "-Os" "-Oz" "-Og" "-g" "-flto" } } */
+/* { dg-final { check-function-bodies "**" "" } } */
+
+/*
+** sublt:
+**	slti	a0,a0,10
+**	ret
+*/
+int sublt (int i) { return i < 10; }
+/*
+** suble:
+**	slti	a0,a0,11
+**	ret
+*/
+int suble (int i) { return i <= 10; }
+/*
+** subgt:
+**	slti	([at][0-9]+),a0,11
+**	xori	a0,\1,1
+**	ret
+*/
+int subgt (int i) { return i > 10; }
+/*
+** subge:
+**	slti	([at][0-9]+),a0,10
+**	xori	a0,\1,1
+**	ret
+*/
+int subge (int i) { return i >= 10; }
+
+/*
+** sublt_z:
+**	srliw	a0,a0,31
+**	ret
+*/
+int sublt_z (int i) { return i < 0; }
+/*
+** suble_z:
+**	slti	a0,a0,1
+**	ret
+*/
+int suble_z (int i) { return i <= 0; }
+/*
+** subgt_z:
+**	sgt	a0,a0,zero
+**	ret
+*/
+int subgt_z (int i) { return i > 0; }
+/*
+** subge_z:
+**	not	([at][0-9]+),a0
+**	srliw	a0,\1,31
+**	ret
+*/
+int subge_z (int i) { return i >= 0; }
+
+/*
+** sublt_z_edge1:
+**	slti	a0,a0,-1
+**	ret
+*/
+int sublt_z_edge1 (int i) { return i < -1; }
+/*
+** suble_z_edge1:
+**	srliw	a0,a0,31
+**	ret
+*/
+int suble_z_edge1 (int i) { return i <= -1; }
+/*
+** subgt_z_edge1:
+**	not	([at][0-9]+),a0
+**	srliw	a0,\1,31
+**	ret
+*/
+int subgt_z_edge1 (int i) { return i > -1; }
+/*
+** subge_z_edge1:
+**	slti	([at][0-9]+),a0,-1
+**	xori	a0,\1,1
+**	ret
+*/
+int subge_z_edge1 (int i) { return i >= -1; }
+
+/*
+** sublt_z_edge2:
+**	slti	a0,a0,1
+**	ret
+*/
+int sublt_z_edge2 (int i) { return i < 1; }
+/*
+** suble_z_edge2:
+**	slti	a0,a0,2
+**	ret
+*/
+int suble_z_edge2 (int i) { return i <= 1; }
+/*
+** subgt_z_edge2:
+**	slti	([at][0-9]+),a0,2
+**	xori	a0,\1,1
+**	ret
+*/
+int subgt_z_edge2 (int i) { return i > 1; }
+/*
+** subge_z_edge2:
+**	sgt	a0,a0,zero
+**	ret
+*/
+int subge_z_edge2 (int i) { return i >= 1; }
+
+/*
+** sublt_li:
+**	li	([at][0-9]+),61440
+**	addi	([at][0-9]+),\1,15
+**	slt	a0,a0,\2
+**	ret
+*/
+int sublt_li (int i) { return i < 0xf00f; }
+/*
+** suble_li:
+**	li	([at][0-9]+),61440
+**	addi	([at][0-9]+),\1,16
+**	slt	a0,a0,\2
+**	ret
+*/
+int suble_li (int i) { return i <= 0xf00f; }
+/*
+** subgt_li:
+**	li	([at][0-9]+),61440
+**	addi	([at][0-9]+),\1,15
+**	sgt	a0,a0,\2
+**	ret
+*/
+int subgt_li (int i) { return i > 0xf00f; }
+/*
+** subge_li:
+**	li	([at][0-9]+),61440
+**	addi	([at][0-9]+),\1,14
+**	sgt	a0,a0,\2
+**	ret
+*/
+int subge_li (int i) { return i >= 0xf00f; }
+
+/*
+** sublt_lui:
+**	li	([at][0-9]+),-65536
+**	sltu	a0,a0,\1
+**	ret
+*/
+int sublt_lui (int i) { return i < 0xffff0000; }
+/*
+** suble_lui:
+**	li	([at][0-9]+),-65536
+**	addi	([at][0-9]+),\1,1
+**	sltu	a0,a0,\2
+**	ret
+*/
+int suble_lui (int i) { return i <= 0xffff0000; }
+/*
+** subgt_lui:
+**	li	([at][0-9]+),-65536
+**	sgtu	a0,a0,\1
+**	ret
+*/
+int subgt_lui (int i) { return i > 0xffff0000; }
+/*
+** subge_lui:
+**	li	([at][0-9]+),-65536
+**	sltu	([at][0-9]+),a0,\1
+**	xori	a0,\2,1
+**	ret
+*/
+int subge_lui (int i) { return i >= 0xffff0000; }
+
+/*
+** sublt_li_edge1:
+**	li	([at][0-9]+),-4096
+**	addi	([at][0-9]+),\1,2047
+**	sltu	a0,a0,\2
+**	ret
+*/
+int sublt_li_edge1 (int i) { return i < 0xfffff7ff; }
+/*
+** suble_li_edge1:
+**	sltiu	a0,a0,-2048
+**	ret
+*/
+int suble_li_edge1 (int i) { return i <= 0xfffff7ff; }
+/*
+** subgt_li_edge1:
+**	sltiu	([at][0-9]+),a0,-2048
+**	xori	a0,\1,1
+**	ret
+*/
+int subgt_li_edge1 (int i) { return i > 0xfffff7ff; }
+/*
+** subge_li_edge1:
+**	li	([at][0-9]+),-4096
+**	addi	([at][0-9]+),\1,2046
+**	sgtu	a0,a0,\2
+**	ret
+*/
+int subge_li_edge1 (int i) { return i >= 0xfffff7ff; }
+
+/*
+** sublt_li_edge2:
+**	slti	a0,a0,2047
+**	ret
+*/
+int sublt_li_edge2 (int i) { return i < 0x000007ff; }
+/*
+** suble_li_edge2:
+**	bseti	([at][0-9]+),zero,11
+**	slt	a0,a0,\1
+**	ret
+*/
+int suble_li_edge2 (int i) { return i <= 0x000007ff; }
+/*
+** subgt_li_edge2:
+**	li	([at][0-9]+),2047
+**	sgt	a0,a0,\1
+**	ret
+*/
+int subgt_li_edge2 (int i) { return i > 0x000007ff; }
+/*
+** subge_li_edge2:
+**	slti	([at][0-9]+),a0,2047
+**	xori	a0,\1,1
+**	ret
+*/
+int subge_li_edge2 (int i) { return i >= 0x000007ff; }
+
+/*
+** sublt_lui_edge:
+**	sltiu	a0,a0,-257
+**	ret
+*/
+int sublt_lui_edge (int i) { return i < 0xfffffeff; }
+/*
+** suble_lui_edge:
+**	sltiu	a0,a0,-256
+**	ret
+*/
+int suble_lui_edge (int i) { return i <= 0xfffffeff; }
+/*
+** subgt_lui_edge:
+**	li	([at][0-9]+),-257
+**	sgtu	a0,a0,\1
+**	ret
+*/
+int subgt_lui_edge (int i) { return i > 0xfffffeff; }
+/*
+** subge_lui_edge:
+**	li	([at][0-9]+),-258
+**	sgtu	a0,a0,\1
+**	ret
+*/
+int subge_lui_edge (int i) { return i >= 0xfffffeff; }
+
+/*
+** u_sublt:
+**	sltiu	a0,a0,10
+**	ret
+*/
+int u_sublt (unsigned int i) { return i < 10; }
+/*
+** u_suble:
+**	sltiu	a0,a0,11
+**	ret
+*/
+int u_suble (unsigned int i) { return i <= 10; }
+/*
+** u_subgt:
+**	li	([at][0-9]+),10
+**	sgtu	a0,a0,\1
+**	ret
+*/
+int u_subgt (unsigned int i) { return i > 10; }
+/*
+** u_subge:
+**	li	([at][0-9]+),9
+**	sgtu	a0,a0,\1
+**	ret
+*/
+int u_subge (unsigned int i) { return i >= 10; }
+
+/*
+** u_sublt_z:
+**	li	a0,0
+**	ret
+*/
+int u_sublt_z (unsigned int i) { return i < 0; }
+/*
+** u_suble_z:
+**	seqz	a0,a0
+**	ret
+*/
+int u_suble_z (unsigned int i) { return i <= 0; }
+/*
+** u_subgt_z:
+**	snez	a0,a0
+**	ret
+*/
+int u_subgt_z (unsigned int i) { return i > 0; }
+/*
+** u_subge_z:
+**	li	a0,1
+**	ret
+*/
+int u_subge_z (unsigned int i) { return i >= 0; }
+
+/*
+** u_sublt_z_edge1:
+**	sltiu	a0,a0,-1
+**	ret
+*/
+int u_sublt_z_edge1 (unsigned int i) { return i < -1; }
+/*
+** u_suble_z_edge1:
+**	li	a0,1
+**	ret
+*/
+int u_suble_z_edge1 (unsigned int i) { return i <= -1; }
+/*
+** u_subgt_z_edge1:
+**	li	a0,0
+**	ret
+*/
+int u_subgt_z_edge1 (unsigned int i) { return i > -1; }
+/*
+** u_subge_z_edge1:
+**	addi	([at][0-9]+),a0,1
+**	seqz	a0,\1
+**	ret
+*/
+int u_subge_z_edge1 (unsigned int i) { return i >= -1; }
+
+/*
+** u_sublt_z_edge2:
+**	seqz	a0,a0
+**	ret
+*/
+int u_sublt_z_edge2 (unsigned int i) { return i < 1; }
+/*
+** u_suble_z_edge2:
+**	sltiu	a0,a0,2
+**	ret
+*/
+int u_suble_z_edge2 (unsigned int i) { return i <= 1; }
+/*
+** u_subgt_z_edge2:
+**	li	([at][0-9]+),1
+**	sgtu	a0,a0,\1
+**	ret
+*/
+int u_subgt_z_edge2 (unsigned int i) { return i > 1; }
+/*
+** u_subge_z_edge2:
+**	snez	a0,a0
+**	ret
+*/
+int u_subge_z_edge2 (unsigned int i) { return i >= 1; }
+
+/*
+** u_sublt_li:
+**	li	([at][0-9]+),61440
+**	addi	([at][0-9]+),\1,15
+**	sltu	a0,a0,\2
+**	ret
+*/
+int u_sublt_li (unsigned int i) { return i < 0xf00f; }
+/*
+** u_suble_li:
+**	li	([at][0-9]+),61440
+**	addi	([at][0-9]+),\1,16
+**	sltu	a0,a0,\2
+**	ret
+*/
+int u_suble_li (unsigned int i) { return i <= 0xf00f; }
+/*
+** u_subgt_li:
+**	li	([at][0-9]+),61440
+**	addi	([at][0-9]+),\1,15
+**	sgtu	a0,a0,\2
+**	ret
+*/
+int u_subgt_li (unsigned int i) { return i > 0xf00f; }
+/*
+** u_subge_li:
+**	li	([at][0-9]+),61440
+**	addi	([at][0-9]+),\1,14
+**	sgtu	a0,a0,\2
+**	ret
+*/
+int u_subge_li (unsigned int i) { return i >= 0xf00f; }
+
+/*
+** u_sublt_lui:
+**	li	([at][0-9]+),-65536
+**	sltu	a0,a0,\1
+**	ret
+*/
+int u_sublt_lui (unsigned int i) { return i < 0xffff0000; }
+/*
+** u_suble_lui:
+**	li	([at][0-9]+),-65536
+**	addi	([at][0-9]+),\1,1
+**	sltu	a0,a0,\2
+**	ret
+*/
+int u_suble_lui (unsigned int i) { return i <= 0xffff0000; }
+/*
+** u_subgt_lui:
+**	li	([at][0-9]+),-65536
+**	sgtu	a0,a0,\1
+**	ret
+*/
+int u_subgt_lui (unsigned int i) { return i > 0xffff0000; }
+/*
+** u_subge_lui:
+**	li	([at][0-9]+),-65536
+**	sltu	([at][0-9]+),a0,\1
+**	xori	a0,\2,1
+**	ret
+*/
+int u_subge_lui (unsigned int i) { return i >= 0xffff0000; }
+
+/*
+** u_sublt_li_edge1:
+**	li	([at][0-9]+),-4096
+**	addi	([at][0-9]+),\1,2047
+**	sltu	a0,a0,\2
+**	ret
+*/
+int u_sublt_li_edge1 (unsigned int i) { return i < 0xfffff7ff; }
+/*
+** u_suble_li_edge1:
+**	sltiu	a0,a0,-2048
+**	ret
+*/
+int u_suble_li_edge1 (unsigned int i) { return i <= 0xfffff7ff; }
+/*
+** u_subgt_li_edge1:
+**	sltiu	([at][0-9]+),a0,-2048
+**	xori	a0,\1,1
+**	ret
+*/
+int u_subgt_li_edge1 (unsigned int i) { return i > 0xfffff7ff; }
+/*
+** u_subge_li_edge1:
+**	li	([at][0-9]+),-4096
+**	addi	([at][0-9]+),\1,2046
+**	sgtu	a0,a0,\2
+**	ret
+*/
+int u_subge_li_edge1 (unsigned int i) { return i >= 0xfffff7ff; }
+
+/*
+** u_sublt_li_edge2:
+**	sltiu	a0,a0,2047
+**	ret
+*/
+int u_sublt_li_edge2 (unsigned int i) { return i < 0x000007ff; }
+/*
+** u_suble_li_edge2:
+**	bseti	([at][0-9]+),zero,11
+**	sltu	a0,a0,\1
+**	ret
+*/
+int u_suble_li_edge2 (unsigned int i) { return i <= 0x000007ff; }
+/*
+** u_subgt_li_edge2:
+**	li	([at][0-9]+),2047
+**	sgtu	a0,a0,\1
+**	ret
+*/
+int u_subgt_li_edge2 (unsigned int i) { return i > 0x000007ff; }
+/*
+** u_subge_li_edge2:
+**	li	([at][0-9]+),2046
+**	sgtu	a0,a0,\1
+**	ret
+*/
+int u_subge_li_edge2 (unsigned int i) { return i >= 0x000007ff; }
+
+/*
+** u_sublt_lui_edge:
+**	sltiu	a0,a0,-257
+**	ret
+*/
+int u_sublt_lui_edge (unsigned int i) { return i < 0xfffffeff; }
+/*
+** u_suble_lui_edge:
+**	sltiu	a0,a0,-256
+**	ret
+*/
+int u_suble_lui_edge (unsigned int i) { return i <= 0xfffffeff; }
+/*
+** u_subgt_lui_edge:
+**	li	([at][0-9]+),-257
+**	sgtu	a0,a0,\1
+**	ret
+*/
+int u_subgt_lui_edge (unsigned int i) { return i > 0xfffffeff; }
+/*
+** u_subge_lui_edge:
+**	li	([at][0-9]+),-258
+**	sgtu	a0,a0,\1
+**	ret
+*/
+int u_subge_lui_edge (unsigned int i) { return i >= 0xfffffeff; }
