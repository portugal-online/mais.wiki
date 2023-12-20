# Before you start

**This guide has been updated for the new repository infrastructure.** 

I am assuming you already have access to gitlab, and have installed a SSH key (strongly adivised). The following steps assume you are using Linux and either debian or ubuntu.

The software is split in two parts, using an hierarchical model. There is a base repository, based on The Things Network GNSE, and a child repository, where most of uAir development takes place. 

# Pre-requesites

You need the ARM gcc toolchain installed (gcc-arm-none-eabi). You might need also the newlib and libstdc++. These are often called gcc-arm-none-eabi, libnewlib-arm-none-eabi and libstdc++-arm-none-eabi-newlib.

For programming you need STM32Programmer software suite. You can get it from <https://www.st.com/en/development-tools/stm32cubeprog.html>

# Installation steps

Check your _ver_sions

Ensure you are running a _git_ version greater than 2.22. Use the following command to verify your _git:_

```
git --version
```

## Clone repository

Create a base directory somewhere to hold the repository (called ${BASE} hereafter).

Issue the following command in that directory:

```plaintext
git clone -b uair git@github.com:fikalab/generic-node-se.git uair-generic-node
```

## Init submodules

Enter the repository directory (should be ${BASE}/uair-generic-node) and issue the following commands:

```plaintext
git submodule init  
git submodule update --remote
```

**Note the use of --remote. This will allow updating submodules to their newest versions.**

## Building the test application

The uAir applications reside on a different directory than standard GNSE applications.

These can be found inside:

`${BASE}/uair-generic-node/Software/mais/uair/Software/app/`

Enter the repository software sub-directory (should be ${BASE}/uair-generic-node/Software/mais/uair/Software/app/uair_lorawan) and issue the following commands:

```plaintext
make
```

## Program the board

In order to program the board from the command line you need STM32Programmer installed. It is assumed that it has been installed in ${STM32PROGRAMMER}, replace below as needed.

Set the location of the programmer by setting the STMPROGRAMMER environment variable. 

`export STMPROGRAMMER=${STM32PROGRAMMER}`

You can add this export to your `~/.profile`

Ensure the shield power setting is set to 3V3. THIS IS IMPORTANT!

Connect the NUCLEO USB port to your computer.

Issue the following commands in the app directory:

```plaintext
make flash
```

## Serial port

The NUCLEO board has a serial port (via USB) which can be used for debugging. Default settings are 115200,8N1.