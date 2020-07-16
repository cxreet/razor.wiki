1. Go to the _heuristic-demo_ directory: `cd heuristic-demo/`.
![](https://github.com/cxreet/razor/blob/master/screenshots/4.png)

2. Trace the program with two inputs:
    * `python debloat_simple.py -c trace -a 2 -b 1`
    * `python debloat_simple.py -c trace -a 3 -b 1`\
    This would generate two trace logs under directory _./logs_.

3. Run Razor step by step:
    1. Merge the logs: `python debloat_simple.py -c merge_log`. The output is _./simple-trace.log_.
    2. Dump the executed instructions: `python debloat_simple.py -c dump_inst`. The output is _./instr.s_.
    3. Instrument the executed instructions: `python debloat_simple.py -c instrument`. The output is _./simple.s_.
    4. Rewrite the binary: `python debloat_simple.py -c rewrite`. The output is _./simple_temp/simple.debloated_.

4. Run the debloated binary:
    * ./simple_temp/simple.debloated 2 1
    * ./simple_temp/simple.debloated 1 2
![](https://github.com/cxreet/razor/blob/master/screenshots/5.png)

5. Apply heuristics:
    * Apply heuristic **zcode** and redo the debloating: `./apply_heuristic.sh 1`.
    ![](https://github.com/cxreet/razor/blob/master/screenshots/6.png)
    * Apply heuristic **zCall** and redo the debloating: `./apply_heuristic.sh 2`.
    ![](https://github.com/cxreet/razor/blob/master/screenshots/7.png)
    * Apply heuristic **zLib** and redo the debloating: `./apply_heuristic.sh 3`.
    ![](https://github.com/cxreet/razor/blob/master/screenshots/8.png)
    * Apply heuristic **zFunc** and redo the debloating: `./apply_heuristic.sh 4`.
    ![](https://github.com/cxreet/razor/blob/master/screenshots/9.png)