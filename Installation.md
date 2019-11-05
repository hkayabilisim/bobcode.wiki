# Prerequisites
* C Compiler
* FFTW3 library and headers

# Compiling
* git clone https://github.com/hkayabilisim/bobcode.git
* cd bobcode
* gcc -std=c99 forcefield?.c bobcode.c  -o bobcode -lfftw3 -lm

Now you should have the executable "bobcode" in the directory. 
