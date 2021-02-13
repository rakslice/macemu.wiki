This is information I accumulated in a hurry while trying to get into fixing bugs in the SheepShaver JIT, and is intended to help other people doing the same, not to be an authoritative reference about it. Take this with a grain of salt.

### Basic approach

SheepShaver works on both machines with a real PowerPC CPU (what it was originally for IIUC), where it is a 'virtual machine' that can use the real CPU for non-privileged instructions, and on machines with some other machine architecture, where it emulates a PowerPC CPU. In general the approach of SheepShaver for PowerPC emulation is that the `powerpc_cpu` object holds all of the state of the CPU at a given time, and code blocks corresponding to the different kinds of PowerPC machine instructions operate on that state to carry out the work of a machine instruction, thereby performing the emulation. In the non-JIT case these code blocks are ordinary (though heavily templated) functions / function objects that the emulator calls directly one after another for whatever the current instruction of the emulated CPU is.  In the JIT case these code blocks are pregenerated host machine assembly language sequences that have been emitted in advance by the `gen_*` member function in the `powerpc_dyngen` object, usually corresponding to a kind of PowerPC machine instruction the emitted code emulates.  Either way, the CPU state lives in the `powerpc_cpu` object; if the PowerPC machine instruction manipulates a register, the emulator's code block for it manipulates the register value in the `powerpc_cpu` object.

A useful overview of the dyngen approach is found in [Fabrice Bellard's paper "QEMU, a Fast and Portable Dynamic Translator" from Usenix '05](https://www.usenix.org/legacy/events/usenix05/tech/freenix/full_papers/bellard/bellard.pdf).  Of course a lot of that is about QEMU features that don't apply to SheepShaver, and it's a bit dense, so it's a bit more useful for confirming parts of an existing understanding than as an introduction.

It should be noted that QEMU abandoned the dyngen after 0.90b, in favour of something more maintainable, a wise move even at the expense of some runtime performance; the dyngen is quite brittle to compilation changes, which as gcc continued to evolve made dyngen' implementation time tradeoff of glue code, compiler flag testing, and code block massaging in exchange for not having to write explicit machine code generation code for different machine architectures less winning. 

It should also be noted that while sheepshaver used QEMU's dyngen it didn't use QEMU's PPC emulation -- you could bolt the dyngen approach onto the side of a variety of different interpretive CPU emulators, and indeed this seems to be what happened.

The JIT code generation that uses the blocks from the dyngen is augmented for x86 and amd64 with more conventional machine code generation by explicit code, for instance for ppc vector operations in `ppc-jit.cpp`.

During JIT-emitted code on `x86` 32-bit Intel, the address of `powerpc_cpu` lives in the `%ebp` register.  The JIT-emitted code uses this pointer both to manipulate the parts of the CPU state that emulated machine instructions operate on, as well as to call other methods of `powerpc_cpu`, such as when calling back in to the JIT as part of block chaining when that is in use.

### A note about debugging

Normally `%ebp` on x86 is used as a stack base pointer; when debugging SheepShaver using `gdb` backtraces stop working right at the point when the JIT-emitted code puts the `powerpc_cpu` pointer into `%ebp`, and start working again at the point where the saved `%ebp` value is restored. For instance in the code emitted by `gen_op_execute`:

```
(gdb) disas /r  0x6270010,+0x40
Dump of assembler code from 0x6270010 to 0x6270050:
   0x06270010:  83 ec 50        sub    $0x50,%esp
   0x06270013:  89 6c 24 4c     mov    %ebp,0x4c(%esp) <---- saves old %ebp to stack
   0x06270017:  8b 6c 24 58     mov    0x58(%esp),%ebp <---- puts new value into %ebp
   0x0627001b:  89 5c 24 48     mov    %ebx,0x48(%esp)
   0x0627001f:  89 74 24 44     mov    %esi,0x44(%esp)
   0x06270023:  89 7c 24 40     mov    %edi,0x40(%esp)
   0x06270027:  ff 64 24 54     jmp    *0x54(%esp)
   0x0627002b:  90      nop
   0x0627002c:  8d 74 26 00     lea    0x0(%esi,%eiz,1),%esi
   0x06270030:  ff 54 24 54     call   *0x54(%esp)     <---- sends execution off to wherever
   0x06270034:  8b 7c 24 40     mov    0x40(%esp),%edi <---- return will come back here
   0x06270038:  8b 74 24 44     mov    0x44(%esp),%esi
   0x0627003c:  8b 5c 24 48     mov    0x48(%esp),%ebx
   0x06270040:  8b 6c 24 4c     mov    0x4c(%esp),%ebp <---- puts saved value back into %ebp
   0x06270044:  83 c4 50        add    $0x50,%esp
   0x06270047:  c3      ret
   0x06270048:  90      nop
   0x06270049:  8d b4 26 00 00 00 00    lea    0x0(%esi,%eiz,1),%esi
```

Code emitted by the JIT, which of course `gdb` has no debug info for, generally has one level of host stack, used by `gen_op_execute` as shown, that `gdb` is not aware of, so backtraces beyond this point are of limited usefulness generally.  I think it's useful to understand why you can sometimes have a backtrace even if `gdb` has no idea what function the current instruction is in, and sometimes not.

But an important thing to keep in mind is that because of the way SheepShaver emulates the PowerPC, the state of the emulated system stack lives in the PowerPC memory and PowerPC registers used for the stack, it doesn't interfere with the host stack. So when there's a crash, no matter how deep into the guest machine stack it is, it's often just one level into the host stack, you can just reload `$ebp` right from the current level of stack and get a backtrace, fwiw:
```
set $ebp = $esp + 0x4c
bt
```