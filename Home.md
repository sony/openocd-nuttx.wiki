This repository was forked from [OpenOCD](http://openocd.org/) v0.9.0 release and [NuttX](http://nuttx.org/) thread support was added by Sony. The repository is now based on v0.10.0.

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

First connect gdb to a target by '```target extended-remote :3333```' then load symbols of NuttX with gdb by '```symbole-file ./nuttx```' , the above hook will be called to let OpenOCD know internal variables of the NuttX to obtain thread information. (NOTE: if you use '```file```' command on gdb, please change the above hook to '```hookpost-file```')

In case that if thread names are not shown correctly on gdb, please try '```stepi```' command on gdb. This will just execute one machine instruction, and re-obtain all thread information from OpenOCD.

In case that if thread states are not shown correctly, please check your NuttX build configuration (e.g. ```CONFIG_DISABLE_SIGNALS, CONFIG_DISABLE_MQUEUE``` in ```defconfig```) and modify ```src/rtos/nuttx_header.h```.

References:

1. Yahoo Groups! NuttX Embedded RTOS forum: [Sony talks about NuttX at ARM TechCon ](https://beta.groups.yahoo.com/neo/groups/nuttx/conversations/topics/13060) 
2. ARM TechCon 2016: [Developing Audio Products with Cortex-M3/NuttX/C++11](http://schedule.armtechcon.com/session/developing-audio-products-with-cortex-m3nuttxc11)
3. Embedded Linux Conference 2017 North America
(https://www.youtube.com/watch?v=T8fLjWyI5nI&t=0s)

