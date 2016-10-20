This repository was forked from [OpenOCD](http://openocd.org/) 0.9.0 release and [NuttX](http://nuttx.org/) thread support was added by Sony.

To get openocd working with the NuttX, please add the following settings to ```~/.gdbinit```.

```
define hookpost-symbol-file
  eval "monitor nuttx.pid_offset %d", &((struct tcb_s *)(0))->pid
  eval "monitor nuttx.xcpreg_offset %d", &((struct tcb_s *)(0))->xcp.regs
  eval "monitor nuttx.state_offset %d", &((struct tcb_s *)(0))->task_state
  eval "monitor nuttx.name_offset %d", &((struct tcb_s *)(0))->name
  eval "monitor nuttx.name_size %d", sizeof(((struct tcb_s *)(0))->name)
end
```

First connect gdb to a target then load symbols of NuttX with gdb, the above hook will be called
to let OpenOCD know internal variables of the NuttX to obtain thread information.

In case that if thread names are not shown correctly on gdb, please try ```stepi``` on gdb. This will just execute one machine instruction, and re-obtain all thread information from OpenOCD.

In case that if thread states are not shown correctly, please check your NuttX configuration (e.g ```CONFIG_DISABLE_SIGNALS, CONFIG_DISABLE_MQUEUE```) and modify ```src/rtos/nuttx_header.h```.

References:

1. Yahoo Groups! NuttX Embedded RTOS forum: [Sony talks about NuttX at ARM TechCon ](https://beta.groups.yahoo.com/neo/groups/nuttx/conversations/topics/13060) 
2. ARM TechCon 2016: [Developing Audio Products with Cortex-M3/NuttX/C++11](http://schedule.armtechcon.com/session/developing-audio-products-with-cortex-m3nuttxc11)
