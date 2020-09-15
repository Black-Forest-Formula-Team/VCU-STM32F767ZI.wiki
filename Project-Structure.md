![project structure](./docs/project-structure/project-structure.png)

The project contains the following files:

* **Core**: <br> Contains main source code. Generated folder.

  * **BFFT**: <br> Source code that is written for the VCU by the BFF team. Contains C++ source as well as header files.
    * **device**: <br> Device layer. Contains device classes.
    * **double-buffering**: <br> Contains implementation for the data ingestion and caching using double buffering approach.
    * **frutil**: <br> Stands for FreeRTOS Utils. Contains C++ code that wraps the FreeRTOS C-API-functions for more convenient use in C++ code.
    * **middleware**: <br> Middleware layer that abstracts the generated code for the STM board. Contains communication implementation, e.g. CAN bus.
    * heap_useNewlib.h: <br> Bugfix for the heap management implementation to be able to use FreeRTOS with dynamic heap allocation.
    * mymain.cpp, mymain.hpp: <br> C++ main function that gets called from main.c. Currently (15.09.2020) contains code for experimental purposes, e.g. testing CAN communication.
  * **Inc**: <br> Header files of generated code
  * **Src**: <br> Source files of generated code
    * main.c: <br> Contains the main function that serves as entry point of program

* **Drivers**: <br> Code provided by STM32CubeIDE

* **Middlewares**: <br> Code provided by STM32CubeIDE
