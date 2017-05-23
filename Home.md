This project contains both the software and RTL design for doing quantized linear model training, presented in our FCCM'17 paper "FPGA-accelerated Dense Linear Machine Learning: A Precision-Convergence Trade-off".

Visit http://zip.ml for more information on ZipML!

## Systems Requirements
* Intel Xeon+FPGA (Version 1)
* Intel(R) QuickAssist QPI-FPGA (Version 4.1.7)

## Usage
### SW
* $ make in SW directory, if you have installed QuickAssist following default instructions. Otherwise change Makefile to point to correct library paths.
* Edit main.cpp to set parameters, load your data, perform training on CPU or FPGA and inference.
### FPGA
* top.vhd is the top level module. There, instantiate either one of floatFSGD, qFSGD or qFSGD_Q1.
* The request and response signals in top.vhd can be connected to the CCI-S interface handler. 
* If you want to use floatFSGD, you need IPs to perform floating point addition, multiplication and conversion (from fixed to float). Please check the component instantiations in floatFSGD.vhd to determine what you need.
### HELP
* Contact https://people.inf.ethz.ch/kkara/


