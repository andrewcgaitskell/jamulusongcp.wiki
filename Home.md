
git clone https://github.com/corrados/jamulus.git

sudo adduser --system --no-create-home jamulus

sudo apt-get install build-essential

sudo apt-get install qt5-qmake

sudo apt-get install qtdeclarative5-dev

libjack-jackd2-dev

sudo apt-get install qt5-default

sudo apt-get install linux-lowlatency-hwe-18.04

qmake Jamulus.pro

make clean

make

qmake "CONFIG+=nosound" Jamulus.pro && make clean && make

to ignore Jack.

Move the resulting Jamulus binary file to a permanent location (you can remove the sources directory).

/usr/local/bin/Jamulus