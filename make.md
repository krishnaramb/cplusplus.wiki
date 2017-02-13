## Contents
1. [make](#make)
2. [cmake]()


### General way of compiling bundle of c++ files:
* to compile all the cpp or c++  files: g++ \*.cpp  or g++ \*.c++
* This will generate `a.exe`. This process might take long time since it compilers all the files irrespective of whether it is changed or not.


### make file
If you have MINGW installed in your machine, locate to the location `~MinGW\bin`. This location contains `make.exe` along with the `g++.exe` and `gcc.exe`. Make sure you put this location in the environment path.
* with this process, we can ask compiler to compile only those files that are changed. This implementation will reduce the comilation time.


###  how to make make file

1. create a file and name it as Makefile without any extension. The general syntax for the command is as below. The second line `action` should be at the sapce one tab.

```
target:dependencies
	action
```

2. output is the executable. I am going to recreate my executable file output whenever my object files user.o and Vector.o changes
3. `g++ user.o Vector.o -o output` means whenever either of these obj files `Vector.o` and `user.o` changes, recompile `user.o`, `Vector.o` into executable `output`. `-o` means create an executable.
4. Now lets instruct our make file how to create the obj files
5. We are creating `user.o` file whenever `user.c++` file changes. The line `g++ -c user.c++` means go ahead and compile file `user.c++` and `-c` flag here means create the object file with the same name .i.e `user.o` file
6. Once you create a `Makefile`, just type `make` in the command prompt and it does work for you and create the executable.
7. `make clean` command will clear all the obj files. In linux you `rm *.o` instead.
8. you should remember that we can run any of the command below starting with `make`. This will invoke the command below it. example, `make run` command will execute `output.exe`.
9. In atom editor, you can directly right click the file Makefile and click `make run`

```
output:user.o Vector.o
	g++ user.o Vector.o -o output


user.o: user.c++
	g++ -c user.c++

Vector.o: Vector.c++ Vector.h
	g++ -c Vector.c++

clean:
	del /f *.o output.exe

run:
	output

```
