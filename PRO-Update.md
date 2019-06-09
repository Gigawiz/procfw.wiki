# Introduction
The PROUPDATE Executable is part of the PRO CFW Project.

Its purpose is to install the Aftermarket Modules to the flash0 NAND partition for later execution through a Quick Start.

# Functionality
The PROUPDATE Executable requires VSH stage NAND writing permission via a PXE environment which temporarily sets the Installer Executable as the main XMB shell.

This PXE environment in turn relies on a Kernel Exploit to setup a minimalistic CFW environment.