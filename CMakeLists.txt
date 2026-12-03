# Copyright (c) 2026 Mecha Systems
# SPDX-License-Identifier: BSD-3-Clause

# ZMK headers are private to the app target, so ZMK modules add their sources to it.
target_sources_ifdef(CONFIG_MECHA_KEYBOARD_LAYER_LEDS app PRIVATE src/layer_leds.c)

target_sources_ifdef(CONFIG_MECHA_KEYBOARD_ROM_BOOTLOADER app PRIVATE src/reboot.c)
