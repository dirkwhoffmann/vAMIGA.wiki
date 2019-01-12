Functions you may want to set a breakpoint to interrupt SAE on startup: 

###### do_start_program() in amiga.js

- Called after a lot of initialization has already happened.
- It sets SAEV_command to SAEC_command_Reset and calls m68k_go().

###### m68k_go() in m68k.js

-  Invokes m68k_cycle() in a separate execution context.

###### m68k_cycle() in m68k.js

- Eventually calls SAER_CPU_run_func(). 
- Points to runNormal() in cpu.js on startup.

###### runNormal() in cpu.js

- We have reached a run loop (beware: there is more than one 😬): 

    	function runNormal() { //m68k_run_2()
		var exit = false;

		while (!exit) {
			
				while (!exit) {
					regs.instruction_pc = getPC();
					//regs.opcode = getInst16_default(0);
					regs.opcode = nextInst16_default();
					SAER.events.do_cycles(cpu_cycles);
					var orw_cycles = iTab[regs.opcode].f(iTab[regs.opcode].p);
					cpu_cycles = orw_cycles[0] * cpucycleunit;
					//cpu_cycles = adjust_cycles(orw_cycles[0] * cpucycleunit);
					SAEV_CPU_cycles = cpu_cycles;

					if (SAEV_spcflags) {
						if (SAER.m68k.do_specialties(cpu_cycles))
							exit = true;
					}
				}
	   }
