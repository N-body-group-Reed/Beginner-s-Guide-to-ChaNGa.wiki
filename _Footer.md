**installing ChaNGa -- step-by-step suggestions: C. Hays**
***

April 20, 2023

Introduction and Summary

1. Charm++ & Changa installed and working on 2 separate machines.

a. Got it working on the ThinkPad first and transferred knowledge to Titan Thread

b. Got testcosmo/run.sh working on both machines

2. Supplemental Material #2 of AJP article by J.W. Powell et al. 2023 -- on arXive -- is basically correct with two issues

a. cmake is required to build Charm++; couldn’t find it on Titan Thread

b. Charm’s netlrts requires the (SSL) libraries; didn’t know where they were

3. Workarounds

a. Install cmake in my home directory and built it there

b. Used multicore (shared memory) communications in Charm instead of network [ (UDP) ]
Cmake Installation
¡On the ThinkPad¿

a. Downloaded latest cmake source code from CMake.org (cmake-3.26.3-linux-x86 64.sh)
1
https://cmake.org/download/ $

b. Copy cmake-3.26.3-linux-x86 64.sh from ThinkPad to Titan Thread /tmp directory

$ scp ./cmake-3.26.3-linux-x86 64.sh christopherhays@titanthread:/tmp c. SSH into Titan Thread $ ssh christopherhays@titanthread

d. Now on Titan Thread

e. Copy /tmp/cmake-3.26.3-linux-x86 64.sh into my home directory

$ cp /tmp/cmake-3.26.3-linux-x86 64.sh

f. Run the shell command to extract the source code

$ sh ./cmake-3.26.3-linux-x86 64.sh

g. Cd into the cmake directory

$ cd (I forgot the name of the directory)

h. Run bootstrap program per instructions, it failed due to missing SSL support

$ ./bootstrap

$ make

i. Run bootstrap again disabling SSL support (this action means we can’t use netlrts)

$ ./bootstrap – -DCMAKE USE OPENSSL=OFF

$ make

j. Add cmake bin directory to my path so Charm’s build command can find it k. $ export $PATH= /cmake/bin:$PATH

`2 ChaNGa Installation`

a. Created a directory for my GIT repositories called “repos” and cd into it 

$ mkdir repos

$ cd repos

b. Clone the Charm source code

$ git clone https://github.com/UIUC-PPL/charm.git

c. Go into the Charm directory

$ cd charm

d. Clone the ChaNGa source code inside the Charm directory 

$ git clone https://github.com/N-BodyShop/changa.git

e. Clone the Utility source code inside the Charm directory

$ git clone https://github.com/N-BodyShop/utility.git

f. Build Charm using shared memory instead of UDP-based network communications

$ ./build ChaNGa multicore-linux-x86 64 –with-production g. Test that Charm built correctly by running ckhello

$ ./bin/ckhello

h. Cd into ChaNGa directory and build ChaNGa

$ cd changa 

$ ./configure

$ make

i. Cd into testcosmo directory and do a test run 

$ cd testcosmo

$ ./run.sh
