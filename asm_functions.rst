Using functions in ASM
======================

main.c

.. code:: c

    #include<stdio.h>
    #include "asm.h"

    main()
    {
       long counter[4];
       asm_func(counter);
       printf("Test: %lu", counter[2]-counter[0]);
    }


%edi - Holds the index of the data item being examined
%ecx - size of the array
%eax - pointer to first item in array
%edx - used for scratch space

asm.S

.. code:: asm

    .section .text
    .globl asm_func
    .type asm_func, @function

    asm_func:
      push %rbx
      push %rcx
      push %rdx
      mov %rax, %rbx
      push %rax
      rdtsc
      mov %rax, 0(%rbx)
      mov %rdx, 1(%rbx)
      imul $333, %rcx
      imul $333, %rcx
      imul $333, %rcx
      imul $333, %rcx
      imul $333, %rcx
      imul $333, %rcx
      imul $333, %rcx
      rdtsc
      mov %rax, 2(%rbx)
      mov %rdx, 3(%rbx)

      pop %rax
      pop %rbx
      pop %rcx
      pop %rdx
      ret


