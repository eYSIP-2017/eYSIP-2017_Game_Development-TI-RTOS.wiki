#### Setup of CCS 7:
   Development can be performed using Code Composer Studio 7 for Mac ([CCS 7 for Mac](http://software-dl.ti.com/ccs/esd/CCSv7/CCS_7_1_0/exports/CCS7.1.0.00016_web_osx.zip)), which does not support certain TI devices (supports Tiva C), but is otherwise straightforward to install.

#### Tivaware Installation:
   Tivaware, a software suite for Tiva C development has no Mac version, hence used [Tivaware for Windows](https://www.cse.iitb.ac.in/~erts/html_pages/Resources/Tiva/SW-TM4C-2.1.2.111.exe), renamed .exe to .zip, and extracted into CCS 7 home folder on Mac. 

#### Running first code:
   Running the code on the MCU is identical to that on Windows, as given in the Lab 0 handout. No hassles regarding drivers and debugging.

#### TI-RTOS Installation:
   Followed the same procedure as in Linux, and used the Resource Explorer for installation of TI-RTOS and XDC Tools. No incompatability issues.

#### Quantum Framework Issues
   Quantum Framework has only limited support for macOS. QM Modelling tool is completely supported but the QPC framework required porting over from Linux. Also gnu-make and GNU ARM Toolchain ported over from Windows. 

#### BIN file dump Issues
    Able to generate bin file from the makefile in example code, but code dumping an issue, with UniFlash programmer completely erasing code on Tiva C to the point where further code cannot be dumped unless completely reset using LMFlash Programmer.