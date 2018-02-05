# Pre-installation

You can download latest _spycor_ release from [here][releases] or clone the git repository (it requires git
installed) issuing:
```
git clone https://github.com/lumik/spycor.git
cd spycor
git submodule update --init
```


# Installation

_MatLab_ is looking for scripts to current working directory so you can place the `spycor.m` and `spycor_functions.m`
files there or you can add _spycor_ to _MatLab_’s **Path**. It is possible using _MatLab_’s GUI (in new _MatLab_
versions on the `Home` tab in the section `Environment` -> `Set Path`) or by issuing command
`addpath('path/to/spycor')`).


[releases]:https://github.com/lumik/spycor/releases
