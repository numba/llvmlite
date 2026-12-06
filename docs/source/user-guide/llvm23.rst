.. _llvm23:

========================
LLVM 23 (llvmlite 0.52+)
========================

As of version 0.52 llvmlite supports LLVM 23. This release upgrades the LLVM
toolchain from LLVM 22 (llvmlite 0.48--0.51). The CMake-based build system,
static linking defaults, and packaging layout introduced in :ref:`llvm20` are
unchanged.

If you are upgrading from llvmlite 0.51 or earlier on LLVM 22, read
:ref:`llvm22` for the notes on the LLVM 22 upgrade, then review the notes
below for LLVM 23.

Unify function exit nodes pass removed
======================================

LLVM 23 removes the ``UnifyFunctionExitNodes`` pass (``mergereturn``), see
https://github.com/llvm/llvm-project/pull/205519. The
``add_unify_function_exit_nodes_pass()`` method of the new pass managers has
been removed accordingly.

Value kinds
===========

LLVM 23 adds a byte type and byte constants.
:class:`~llvmlite.binding.ValueKind` gains ``constant_byte``, and the numeric
values of the kinds that follow ``constant_int`` are shifted by one, as in
LLVM's ``LLVMValueKind`` enum.

Conditional branch operands
===========================

The operands of a conditional ``br`` instruction, as returned by
:attr:`ValueRef.operands <llvmlite.binding.ValueRef.operands>`, are now in
successor order: the condition, the "true" destination, then the "false"
destination. With LLVM 22 the two destinations came in the reverse order.

Printing of special floating-point values
=========================================

LLVM 23 changes the textual form of some floating-point constants. For example,
an infinity is now printed as ``+inf`` and a quiet NaN as ``+qnan`` instead of
their hexadecimal bit patterns. The IR text produced by :mod:`llvmlite.ir` is
unchanged and LLVM 23 still accepts it.

Known material issues with LLVM 23
==================================

The issues listed in :ref:`llvm22-known-material-issues` were known with
LLVM 22 and may still apply on LLVM 23; please report regressions or fixes on
the issue tracker.
