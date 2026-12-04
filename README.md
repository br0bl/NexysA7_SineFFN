# NexysA7_SineFFN

An FPGA implementation of a quantized feedforward neural network that approximates the sine function. Written in Verilog for the Digilent Nexys A7, the project explores how a trained neural network can be evaluated using integer arithmetic and a shared hardware datapath.

The FPGA receives a quantized angle over UART, evaluates the network, and returns a quantized sine approximation. An included ESP32 sketch provides a serial interface for entering angles in degrees and displaying the results.

**Status: work in progress.** The repository contains the inference hardware, trained parameters, reference model, verification sources, and UART demonstration components.

## Network and hardware architecture

The network has one input, two hidden layers of 16 neurons each, and one output:

| Layer | Inputs | Neurons | Activation |
| --- | ---: | ---: | --- |
| Hidden 1 | 1 | 16 | ReLU |
| Hidden 2 | 16 | 16 | ReLU |
| Output | 16 | 1 | Linear |

Weights and activations use signed 8-bit integers, while biases and accumulators use signed 32-bit integers. The architecture reuses a pipelined multiply-accumulate unit across the network, processing neurons sequentially. Trained weights and biases are stored in ROM, and intermediate activations are retained between layers.

A shared requantizer scales each accumulated result back to an 8-bit activation using layer-specific constants, rounding, zero-point adjustment, and saturation. Its multiplication stage uses a six-stage signed multiplier. The network dimensions and quantization parameters are fixed in the current design.

## UART demonstration

The top-level module connects the inference core to UART receive and transmit modules operating at 115200 baud. Each request contains one signed 8-bit input, and each response contains one signed 8-bit output. Communication uses the Nexys A7's Pmod JA header.

The ESP32 host example converts an angle from degrees to radians, quantizes it for the network, and sends it to the FPGA. It then converts the returned value into a sine approximation for display. The system handles one request at a time.

## Verification

Python tests built with cocotb compare the inference core against the included INT8 TensorFlow Lite model using LiteRT reference kernels. The tests cover all 256 possible input values and compare both hidden-layer activations and final outputs. Reset behavior is also checked.

Additional testbenches exercise the MAC, pipelined multiplier, parameter ROMs, and requantizer. These include directed arithmetic cases, randomized inputs, and control checks. Verification remains in progress: the standalone requantizer reference still uses an older rounding procedure, and no UART integration testbench is included.

## Repository contents

| Directory | Contents |
| --- | --- |
| [sources/](sources/) | Inference core, arithmetic units, parameter ROMs, and UART modules |
| [sources/mem/](sources/mem/) | Trained weights and biases for all three layers |
| [constraints/](constraints/) | Nexys A7 clock and pin constraints |
| [simulation/cocotb/](simulation/cocotb/) | Python verification, reference helpers, and the quantized model |
| [simulation/verilog/](simulation/verilog/) | Verilog and SystemVerilog component testbenches |
| additional sources/ | ESP32 host demonstration sketch |

The repository currently focuses on a fixed-model inference implementation and its verification. Training and parameter-export scripts, a packaged Vivado project, and FPGA utilization or timing reports are not included.
