# Building
The following build instructions are targeted at Debianlike distros, this includes Ubuntu, Mint, and derivatives.

## Install dependencies
To cross compile BioFoV for windows you will need some dependencies.
The best way to check which are those it to take a look at the project's [travis config file](https://github.com/BioFoV/BioFoV/blob/master/.travis.yml)

here is a list of the current dependencies in non-formated text for easy copy paste:
```
# For building
mingw-w64
make
pkg-config
git
wget
build-essential
libxcb1-dev
libx11-dev
yasm
cmake
zip
# For documentation
doxygen
graphviz
```

## Clone the project
Use git, if you don't have it, you don't know what you are missing.
```
git clone https://github.com/mamoit/BioFoV.git
```

## Build all the things!
This next command will take its time, since it will build both Qt and OpenCV for both MS Windows and linux, so make sure you have plenty of space to go around and a decent mug of coffee.
```
make all
```
Check if the output `BioFoV-windows` and `BioFoV-linux` zip files were generated.

If so, you are not done yet!

## Fork this project!
 1. Fork this
 2. patch this
 3. pull request this
 4. report issues
 5. discuss
 6. say bad things
 7. good things
 8. anything really...

All opinions are welcome :+1: