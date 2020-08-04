There are 10 programs under directory _/root/workspace/razor/benchmarks/core-utilities_. For each program, run Razor with/without applying heuristics to get the results: (1) code reduction rate (CRR); (2) number of failed testing inputs.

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

The following are an example to get the code reduction rates (CRRs) and the numbers of failed testing inputs for **bzip2**.
1. Run and trace the binary with inputs under _train_ : `python run_razor.py train`.
2. Debloat the binary without applying heuristics : `python run_razor.py debloat`.
3. Run the debloated binary with inputs under _test_ : `python run_razor.py test`.
    * To focus on the failed cases with `Floating point exception` : `python run_razor.py test | grep "Floating point exception"`
![](https://github.com/cxreet/razor/blob/master/screenshots/11.png)
    * As we can see, <u> there are **6** failed testing inputs without applying any heuristics. </u>
4. Get CRR:
    * Get the code size of the original binary : `python ../../../tools/get_code_size.py ./bzip2.orig`
    * Get the code size of the debloated binary : `python ../../../tools/get_code_size.py ./bzip2.orig_temp/bzip2.orig.debloated`
    * Calculate the CRR : `python -c "print (old_size-new_size)/float(old_size)"`
    ![](https://github.com/cxreet/razor/blob/master/screenshots/12.png)
    * As we can see, <u> the CRR without applying any heuristics is **62.4%** </u>.
5. Apply heuristic **zCode**:
    * `python run_razor.py extend_debloat 1`
    * Get failed cases when running the new debloated binary: `python run_razor.py test | grep "Floating point"`
![](https://github.com/cxreet/razor/blob/master/screenshots/13.png)
    * As we can see, <u> there are **5** failed testing inputs with applying heuristic **zCode**. </u>
    * Get the code size of the original binary : `python ../../../tools/get_code_size.py ./bzip2.orig`
    * Get the code size of the debloated binary : `python ../../../tools/get_code_size.py ./bzip2.orig_temp/bzip2.orig.debloated`
    * Calculate the CRR : `python -c "print (old_size-new_size)/float(old_size)"`
    ![](https://github.com/cxreet/razor/blob/master/screenshots/14.png)
    * As we can see, <u> the CRR with applying heuristics **zCode** is **62.4%** </u>.
6. Apply heuristic **zCall**:
    * `python run_razor.py extend_debloat 2`
    * Get failed cases when running the new debloated binary: `python run_razor.py test | grep "Floating point"`
![](https://github.com/cxreet/razor/blob/master/screenshots/15.png)
    * As we can see, <u> there are **1** failed testing inputs with applying heuristic **zCall**. </u>
    * Get the code size of the original binary : `python ../../../tools/get_code_size.py ./bzip2.orig`
    * Get the code size of the debloated binary : `python ../../../tools/get_code_size.py ./bzip2.orig_temp/bzip2.orig.debloated`
    * Calculate the CRR : `python -c "print (old_size-new_size)/float(old_size)"`
    ![](https://github.com/cxreet/razor/blob/master/screenshots/16.png)
    * As we can see, <u> the CRR with applying heuristics **zCall** is **59.9%** </u>.
7. Apply heuristic **zLib**:
    * `python run_razor.py extend_debloat 3`
    * Get failed cases when running the new debloated binary: `python run_razor.py test | grep "Floating point"`
![](https://github.com/cxreet/razor/blob/master/screenshots/17.png)
    * As we can see, <u> there are **0** failed testing inputs with applying heuristic **zLib**. </u>
    * Get the code size of the original binary : `python ../../../tools/get_code_size.py ./bzip2.orig`
    * Get the code size of the debloated binary : `python ../../../tools/get_code_size.py ./bzip2.orig_temp/bzip2.orig.debloated`
    * Calculate the CRR : `python -c "print (old_size-new_size)/float(old_size)"`
    ![](https://github.com/cxreet/razor/blob/master/screenshots/18.png)
    * As we can see, <u> the CRR with applying heuristics **zLib** is **24.8%** </u>.
    * **Since there are no failed cases, you might stop here.**
8. Apply heuristic **zFunc**:
    * `python run_razor.py extend_debloat 4`
    * Get failed cases when running the new debloated binary: `python run_razor.py test | grep "Floating point"`
![](https://github.com/cxreet/razor/blob/master/screenshots/19.png)
    * As we can see, <u> there are **0** failed testing inputs with applying heuristic **zFunc**. </u>
    * Get the code size of the original binary : `python ../../../tools/get_code_size.py ./bzip2.orig`
    * Get the code size of the debloated binary : `python ../../../tools/get_code_size.py ./bzip2.orig_temp/bzip2.orig.debloated`
    * Calculate the CRR : `python -c "print (old_size-new_size)/float(old_size)"`
    ![](https://github.com/cxreet/razor/blob/master/screenshots/20.png)
    * As we can see, <u> the CRR with applying heuristics **zFunc** is **24.8%** </u>.
9. So the CRRs and the numbers of failed testing inputs for **bzip2** are:
![](https://github.com/cxreet/razor/blob/master/screenshots/21.png)