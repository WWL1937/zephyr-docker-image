cmake_minimum_required(VERSION 3.20.0)

set(BOARD nucleo_f103rb)                      # ARM: STM32
# set(BOARD esp32c3_devkitc)                  # RISC-V: ESP32-C3
# set(BOARD esp32s3_devkitc/esp32s3/procpu)   # Xtensa: ESP32-S3
# set(BOARD qemu_x86)                         # X86: QEMU

find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(app_proj)

target_sources(app PRIVATE
        src/main.c
)
