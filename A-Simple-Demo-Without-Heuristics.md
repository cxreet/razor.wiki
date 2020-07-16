1. Go to the _./simple-demo_ directory: `cd ~/workspace/razor/simple-demo/`.
![](https://github.com/cxreet/razor/blob/master/screenshots/1.png)

2. Trace the program with two inputs:
    * `python debloat_simple.py -c trace -a 1 -b y`
    * `python debloat_simple.py -c trace -a 0 -b y`\
    This would generate two trace logs under directory _./logs_.

3. Run Razor step by step:
    1. Merge the logs: `python debloat_simple.py -c merge_log`. The output is _./simple-trace.log_.
    2. Dump the executed instructions: `python debloat_simple.py -c dump_inst`. The output is _./instr.s_.
    3. Instrument the executed instructions: `python debloat_simple.py -c instrument`. The output is _./simple.s_.
    4. Rewrite the binary: `python debloat_simple.py -c rewrite`. The output is _./simple_temp/simple.debloated_.

4. Run the debloated binary:
    * ./simple_temp/simple.debloated 1 y
    * ./simple_temp/simple.debloated 0 y
    * ./simple_temp/simple.debloated 1 n
    * ./simple_temp/simple.debloated 0 n
    ![](https://github.com/cxreet/razor/blob/master/screenshots/3.png)