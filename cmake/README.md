# Table of contents
- [install](#install)
- [add_dependencies](#add_dependencies)
- [make files and make tools](#make-files-and-make-tools)
- [yocto](#yocto-build)

## make files and make tools

## install
- CMAKE_INSTALL_PREFIX or DESDIR
    ```cmake
    set(CMAKE_INSTALL_PREFIX "${CMAKE_BINARY_DIR}/" CACHE STRING "Set install prefix for this project" FORCE)
    make install DESTDIR=/home/as
    ```
- Output Artifacts
- RUNTIME, ARCHIVE, LIBRARY

## add_dependencies

## file
Handle with files based on file system

## set()
Handle with normal, cache, environment variables

Create list separated by ;

## list()
Provide operations with list

Create list = set()

## yocto build