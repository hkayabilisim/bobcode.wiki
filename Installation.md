# Prerequisites
* C Compiler
##  FFTW3 library and headers
* wget http://fftw.org/fftw-3.3.8.tar.gz
* tar zxvf fftw-3.3.8.tar.gz  
* cd fftw-3.3.8
* ./configure 
* make
* sudo make install

# Compiling
* git clone https://github.com/hkayabilisim/bobcode.git
* cd bobcode
* gcc -std=c99 forcefield?.c bobcode.c  -o bobcode -lfftw3 -lm

Now you should have the executable "bobcode" in the directory. 
