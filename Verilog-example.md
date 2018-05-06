# Test circuit for T-type Flip flop.
In this example we'll make a counter using four T-type flip-flops.

You can find resulting schematic and relevant files for this example in the directory *gnetlist/examples/verilog/T_FF_example* of your Lepton EDA repository.

![verilog_rip_test](https://user-images.githubusercontent.com/1515901/31175179-70368b26-a91f-11e7-95ce-42bc577d5ae5.png)

In order to simulate this schematic, proceed as follows.

Use verilog backend for netlist generation:
> lepton-netlist -g verilog -o verilog_modules/RIPPLE_COUNT.v sch/verilog_rip_test.sch

Compile the test (use [Icarus Verilog compiler](http://iverilog.icarus.com/) for this):
> iverilog -y verilog_modules/ -o dummy_test.out dummy_test.v

Generate an output VCD file with the result of simulation:
> ./dummy_test.out

Open the result *vcd* file in [gtkwave](http://gtkwave.sourceforge.net/) and play with it:
> gtkwave test.vcd

![verilog_rip_test_gtkwave](https://user-images.githubusercontent.com/1515901/39672860-e49fabc8-513a-11e8-8afa-db600926458e.png)