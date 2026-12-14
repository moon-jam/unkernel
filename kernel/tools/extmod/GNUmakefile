# SPDX-License-Identifier: GPL-2.0-or-later
# Copyright (C) 2026 Panda Wu
# The GNUmakefile of a kernel build tree for the guest (kernel/build.sh
# modules, /lib/modules/RELEASE/build), which make reads instead of Kbuild's
# Makefile, so that what builds a module on any Linux builds one here:
#
#   make -C /lib/modules/$(uname -r)/build M=$PWD [modules|clean|...]
#
# The kernel is wasm64 while uname -m says aarch64, so the architecture and
# the tools are named here: clang 21 or newer, wasm-ld and wasm-opt, which on
# Alpine are the packages clang, lld and binaryen. They win over a CC= or an
# ARCH= that a module's own Makefile passes.

goals := $(or $(MAKECMDGOALS),modules)

.PHONY: $(goals)
$(goals):
	+@$(MAKE) --no-print-directory -f Makefile ARCH=wasm \
		CC=$(CURDIR)/scripts/kw-clang LD=wasm-ld $@
