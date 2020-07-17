There are 10 programs under directory _/root/workspace/razor/benchmarks/core-utilities_. For each program, run Razor with/without applying heuristics to get the results: (1) code reduction rate; (2) number of failed testing inputs.

Let's take **bzip2** as an example.
![](https://github.com/cxreet/razor/blob/master/screenshots/10.png)
* _bzip2-1.0.5.c.orig.c_ : the source code.
* _bzip2.orig_ : the binary.
* _train_ : the directory that contains training inputs for profiling.
* _test_ : the directory that contains testing inputs for evaluating the debloated binary.
* _run_razor.py_ : the helper script for running Razor, it takes commands:
    * `train` : Trace the original binary with the inputs under _train_, get the traces &#8594; _./logs_.
    * `debloat` : 
        * Merge the logs &#8594; _%program-trace.log_
        * Dump the executed instructions &#8594; _instr.s_
        * Instrument the executed instructions &#8594; _%program.s_
        * Rewrite the binary &#8594; _%program.orig_temp/%program.orig.debloated_
    * `test` : Run the debloated binary with the inputs under _test_.
    * `extend_debloat [1|2|3|4]` : Use heuristics (1 &#8594; **zCode**, 2 &#8594; **zCall**, 3 &#8594; **zLib**, 4 &#8594; **zFunc**) to extend the merged log (i.e., _%program-trace.log_) and debloat the binary (i.e., dumping the executed instruction, instrumentation, rewriting the binary). The newly debloated binary would overwrite _%program.orig_temp/%program.orig.debloated_.
    * `clean` : Clean the outputs under current directory.
