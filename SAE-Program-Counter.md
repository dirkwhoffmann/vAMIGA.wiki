There are four (😲) different variables storing some variant of the program counter: 

###### regs.pc
- The program counter at the beginning of an instruction execution. Keeps stable until the executed instruction has moved the program counter to its final position.

###### regs.pc_p
- Incremented while the CPU executed the current command. Hence, this variable stores the "real" program counter, meaning the value of the PC CPU register. 

###### regs.pc_old_p
- When the instruction is read in completely (mnemonic + data), this variable is set to regs.pc_p. 

###### regs.instruction_pc
- Similar to regs.pc_p? (makes no sense 🤔).

Some important functions: 

- Assigning a value to the PC

      function setPC(newpc) { //m68k_setpc()
          regs.instruction_pc = regs.pc = newpc;
          regs.pc_p = regs.pc_oldp = newpc;
      }
  Sets all four pc variables to the passed in value 

- Reading the PC

      function getPC() { //m68k_getpc()
          return regs.pc + (regs.pc_p - regs.pc_oldp);
      }

- Incrementing the PC

      function incPC(o) { //m68k_incpc()
          regs.pc_p += o;
      }

- Updating the PC

      function syncPC() {
          setPC(getPC());
      }

  After calling, all four pc variables equal `regs.pc + (regs.pc_p - regs.pc_oldp)`
