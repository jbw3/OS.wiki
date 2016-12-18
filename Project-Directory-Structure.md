# Project Directory Structure

The project directory structure is laid out in the following way:

```
OS
├── bin
├── doc
├── lib
├── src
│   ├── kernel
│   │   └── arch
│   │       ├── arm
│   │       │   └── cortexA7
│   │       └── x86
│   │           ├── 32Bit
│   │           ├── 64Bit
│   │           └── common
│   ├── libs
│   │   ├── c
│   │   └── c++
│   └── programs
└── tools
```


## doc

Documentation directory.


## src

Source code directory.


## tools

This directory contains various tools to aid in development.
This includes scripts to build GCC, create an OS ISO image, etc.
