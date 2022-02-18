The HUBERT project is an attempt at using Intel’s HLS tools to demonstrate the benefits of unary on a real application (BERT). 

The current state of the code base is very limited in scope. There are two main repositories that are used in the development of this project

I-BERT-for-HUBERT: The python implementation of I-BERT. This repo is a modified version of the original I-BERT repo that facilitates testing and has scripts for exporting data from the middle of the program. The test suite is GLUE but we only use the MNLI subtest to generate data. https://github.com/DeanKamen/I-BERT-for-HUBERT 
OpenCL-HUBERT: the C++ translation of the python code that is used to implement I-BERT in HLS. This is what the Intel HLS compiler compiles. Only quantact and softmax are implemented PROPERLY at the time of writing this. This repo has the matrix math library https://github.com/DeanKamen/OpenCL-HUBERT.
An old and un-compile-able version of this project can be found at: https://github.com/DeanKamen/HUBERT. This hass all layers implemented but using dynamic memory allocation and the such (illegal in HLS).


## Important files in the I-BERT-for-HUBERT repository:
Export_model_weights.py and verify_model_weights.py are pretty well self documented. They find a way to extract the weights and biases in a trained model for later use.

 Test-module.py  is used to run the model in inference mode so that we can edit the source code to output intermediate results and have sample input and output. I run this the most often

/fairseq/quantization/utils/   contains the main source code that specifies how each layer should be running. I have made edits so that I can export data by editing these python files. 

## Breakdown of the OpenCL-HUBERT repository
To compile this code you need to have intel Quartus with the HLS extension installed and a properly set up VS2017 environment. The VS environment needs to be launched via the i++ console, or the pragmas will throw a bunch of warnings and errors.

The Makefile and build.bat are nearly identical and should be kept that way, as they allow compilation on a linux environment and a windows environment respectively.

There are two main() files. One for unit testing of the tensor functions (testbench.cpp) and the other for running quantization, softmax, and whatever other modules are implemented (BERT_testbench.cpp). Since the tests pass, you should be able to work under just BERT_testbench.cpp. 


### Top down:

BERT_testbench.cpp: This file initializes the memory, weights, and biases used by quantact and softmax. It then calls softmax() on some sample input. 

Softmax.cpp: This copies (only in inference mode) the functionality of I-BERT’s softmax layer found in the  “/fairseq/quantization/utils/quant_modules.py” file. It calls quantact as a subfunction.

Quantact.cpp: This copies the functionality of I-BERT’s Quantact.cpp layer found in “/fairseq/quantization/utils/quant_modules.py”

Tensor3d.cpp: This implements tensor operations in “3d” meaning that a third dimension is supported. Includes functions for converting to 2d or flattening. 

Tensors.cpp: This implements tensor operation in 2d using typedef-ed float arrays. This may be changed to int arrays in the future as there is no need for float operations in I-BERT.

All other files are either 
Complex tensor operations
Structs used for organizations
Normal header files




