# Welcome to SIPPY!
### Systems Identification Package for PYthon (SIPPY)

The main objective of this code is to provide different identification methods
to build linear models of dynamic systems, starting from input-output collected
data. The models can be built as transfer functions or state-space models in
discrete-time domain. The Python user has many options in terms of identification
algorithms and in terms of settings to look for the best model. 
It is developed by Giuseppe Armenise at the Department of Civil and Industrial Engineering of University of Pisa under supervision of [Prof. Gabriele Pannocchia](https://people.unipi.it/gabriele_pannocchia/). The identification code is distributed under the LGPL license, meaning the code can be used royalty-free even in commercial applications.
The developed code is quite simple to use and, having default settings, it can 
be used by beginners but also by experts, having many adjustable settings that
can be changed according to the particular case. Furthermore, there are some
functions that the user can use, e.g. to test if the identified system follows the
plant data. The two main structures (ARX and ARMAX) of input-output models 
are proposed, both in the SISO case, for which the information criteria 
are available, and in the MIMO case. For the state space model structure, 
different algorithms are available (also with the information criteria):
* N4SID;
* MOESP;
* CVA;
* PARSIM-S;
* PARSIM-P;
* PARSIM-K.

The code has been implemented in Python 2.7, compatible with Python 3.6, (download it [here](https://www.python.org/downloads/)) and requires the following packages:
NumPy, SciPy, control, math, Slycot, Future (See installation instruction [here](http://python-future.org/quickstart.html#installation)).
The Slycot package is available at:
\begin{verbatim}
https://pypi.python.org/pypi/slycot/0.2.0
\end{verbatim}
Alternatively the binaries can be found at:
\begin{verbatim}
https://www.lfd.uci.edu/~gohlke/pythonlibs/
\end{verbatim}

The Identification_code is distributed as packed file Identification_code.zip (download it from [here](https://github.com/GArmenise/SIPPY)) that contains the following items:
* `user_guide.pdf`: documentation for Identification_code usage.
* `sys_identification.py`: main file containing the function that has to be recalled to perform the
identifications.
* `example_armax_MIMO.py`: example of usage of the Identification_code for ARMAX systems (multi input-multi output case).
* `example_arx_MIMO.py`: example of usage of the Identification_code for ARX systems (multi input-multi output case).
* `example_armax.py`: example of usage of the Identification_code for ARMAX systems (single input-single output case, using the information criteria).
* `SS_example.py`: example of usage of the Identification_code for State-space systems.
* `lib\functionset.py`:  file containing most of the functions used by the identification functions
and other useful functions (see the user_guide for the usage).
* `lib\functionsetSIM.py`: additional functions used by the Subspace identification functions
and other useful functions for state space models (see the user_guide for the usage).

In the folder `lib\` there are other files `.py`, that are called by the main file, so the user has
not to use them.