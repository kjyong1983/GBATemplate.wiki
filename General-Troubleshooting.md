### Problem: undefined reference ...

Creating master header: all_gfx.h
main.c
arm-none-eabi-gcc -MMD -MP -MF /c/Projects/GBATemplate/build/main.d -mcpu=arm7tdmi -mtune=arm7tdmi -O2 -Wall -I/c/Projects/GBATemplate/include -IC:\tonccode/tonclib/include -I/c/Projects/GBATemplate/build -ffast-math -fno-strict-aliasing -DNDEBUG -mthumb-interwork -mthumb -c /c/Projects/GBATemplate/source/main.c -o main.o
Linking cartridge
arm-none-eabi-gcc -specs=gba.specs -mthumb-interwork -mthumb -Wl,-Map,GBATemplate.map  main.o   -L/c/Projects/GBATemplate -LC:\tonccode/tonclib/lib -ltonc -lgfx -o /c/Projects/GBATemplate/GBATemplate.elf
c:/devkitpro/devkitarm/bin/../lib/gcc/arm-none-eabi/10.2.0/../../../../arm-none-eabi/bin/ld.exe: C:\tonccode/tonclib/lib\libtonc.a(tte_main.o): in function `tte_cmd_next':
tte_main.c:(.text+0x240): undefined reference to `__ctype_ptr__'
c:/devkitpro/devkitarm/bin/../lib/gcc/arm-none-eabi/10.2.0/../../../../arm-none-eabi/bin/ld.exe: C:\tonccode/tonclib/lib\libtonc.a(tte_main.o): in function `tte_cmd_default':
tte_main.c:(.text+0x614): undefined reference to `__ctype_ptr__'
c:/devkitpro/devkitarm/bin/../lib/gcc/arm-none-eabi/10.2.0/../../../../arm-none-eabi/bin/ld.exe: tte_main.c:(.text+0x7b4): undefined reference to `__ctype_ptr__'
collect2.exe: error: ld returned 1 exit status
make[1]: *** [C:\tonccode/tonc_rules:42: /c/Projects/GBATemplate/GBATemplate.elf] Error 1
make: *** [Makefile:157: build] Error 2

**Solution**: re-make `libtonc.a` in <`PATH-TO-TONCCODE`>/tonclib.