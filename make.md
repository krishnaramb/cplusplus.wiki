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



### What a Rule Looks Like
```
target … : prerequisites …
        recipe
        …
        …
```

### A Simple Makefile
```
edit : main.o kbd.o command.o display.o \
       insert.o search.o files.o utils.o
        cc -o edit main.o kbd.o command.o display.o \
                   insert.o search.o files.o utils.o

main.o : main.c defs.h
        cc -c main.c
kbd.o : kbd.c defs.h command.h
        cc -c kbd.c
command.o : command.c defs.h command.h
        cc -c command.c
display.o : display.c defs.h buffer.h
        cc -c display.c
insert.o : insert.c defs.h buffer.h
        cc -c insert.c
search.o : search.c defs.h buffer.h
        cc -c search.c
files.o : files.c defs.h buffer.h command.h
        cc -c files.c
utils.o : utils.c defs.h
        cc -c utils.c
clean :
        rm edit main.o kbd.o command.o display.o \
           insert.o search.o files.o utils.o
```
* this makefile  describes the way an executable file called edit depends on eight object files which, in turn, depend on eight C source and three header files.
* We split each long line into two lines using backslash \


### How make Processes a Makefile
* By default, make starts with the first target (not targets whose names start with ‘.’). This is called the **default goal**.
* **Goals** are the targets that make strives ultimately to update
* In the simple example of the previous section, **the default goal is to update the executable program edit; therefore, we put that rule first**.
* In the simple example of the previous section, t**he default goal is to update the executable program edit; therefore, we put that rule first**.:cupid:
* make reads the makefile in the current directory and begins by processing the first rule
* In the example, this rule is for relinking edit; but before make can fully process this rule, it must process the rules for the files that edit depends on, which in this case are the object files. Each of these files is processed according to its own rule. These rules say to update each ‘.o’ file by compiling its source file. The recompilation must be done if the source file, or any of the header files named as prerequisites, is more recent than the object file, or if the object file does not exist.
* If some other rule is not depended on by the goal (or anything it depends on, etc.), that rule is not processed, unless you tell make to do so (with a command such as make clean).

### Variables Make Makefiles Simpler

```
edit : main.o kbd.o command.o display.o \
              insert.o search.o files.o utils.o
        cc -o edit main.o kbd.o command.o display.o \
                   insert.o search.o files.o utils.o
```
* Such duplication is error-prone; if a new object file is added to the system, we might add it to one list and forget the other.
* We can eliminate the risk and simplify the makefile by using a **variable**
* **Variables allow a text string to be defined once and substituted in multiple places later**
```
objects = main.o kbd.o command.o display.o \
          insert.o search.o files.o utils.o
```
* Each place we want to put a list of the object file names, we can substitute the variable’s value by writing `$(objects)`
* After using variable, the makefile will look like
```
objects = main.o kbd.o command.o display.o \
          insert.o search.o files.o utils.o

edit : $(objects)
        cc -o edit $(objects)
main.o : main.c defs.h
        cc -c main.c
kbd.o : kbd.c defs.h command.h
        cc -c kbd.c
command.o : command.c defs.h command.h
        cc -c command.c
display.o : display.c defs.h buffer.h
        cc -c display.c
insert.o : insert.c defs.h buffer.h
        cc -c insert.c
search.o : search.c defs.h buffer.h
        cc -c search.c
files.o : files.c defs.h buffer.h command.h
        cc -c files.c
utils.o : utils.c defs.h
        cc -c utils.c
clean :
        rm edit $(objects)
```
* There are two ways that a variable in GNU make can have a value; we call them the two flavors of variables.
* The first flavor of variable is a **recursively expanded variable**
* Variables of this sort are defined by lines using ‘=’
* The value you specify is installed verbatim; if it contains references to other variables, these references are expanded whenever this variable is substituted (in the course of expanding some other string). When this happens, it is called recursive expansion
```
foo = $(bar)
bar = $(ugh)
ugh = Huh?

all:;echo $(foo
```
* echo ‘Huh?’: ‘$(foo)’ expands to ‘$(bar)’ which expands to ‘$(ugh)’ which finally expands to ‘Huh?’.
```
CFLAGS = $(CFLAGS) -O
```
* it will cause an infinite loop in the variable expansion. (Actually make detects the infinite loop and reports an error.)
* **Simply expanded variables are defined by lines using ‘:=’ or ‘::=’**

### Automatic Variables [gnu.org](https://www.gnu.org/software/make/manual/html_node/Automatic-Variables.html)
* **Suppose you are writing a pattern rule to compile a ‘.c’ file into a ‘.o’ file: how do you write the ‘cc’ command so that it operates on the right source file name?**
* You cannot write the name in the recipe, because the name is different each time the implicit rule is applied.
* What you do is use **a special feature of make, the _automatic variables._**
* These variables have values computed afresh for each rule that is executed, based on the target and prerequisites of the rule. **In this example, you would use ‘$@’ for the object file name and ‘$<’ for the source file name.**
* It’s very important that you recognize the limited scope in which automatic variable values are available: **they only have values within the recipe**.
* In particular, you cannot use them anywhere within the target list of a rule; they have no value there and will expand to the empty string.
* Also, they cannot be accessed directly within the prerequisite list of a rule. **A common mistake is attempting to use $@ within the prerequisites list**; this will not work

### Table of automatic variables:
* `$@`   --> The file name of the target of the rule
* `$<`   --> The name of the first prerequisite. If the target got its recipe from an implicit rule, this will be the first prerequisite added by the implicit rule
* `$?`   --> The names of all the prerequisites that are newer than the target, with spaces between them
* `$^`   --> The names of all the prerequisites, with spaces between them.


### Letting make Deduce the Recipes
* It is not necessary to spell out the recipes for compiling the individual C source files, because make can figure them out: it has an _implicit rule_ for updating a `.o` file from a correspondingly named `.c` file using a `cc -c` command.

* it will use the recipe ‘cc -c main.c -o main.o’ to compile main.c into main.o. e can therefore omit the recipes from the rules for the object files
* When a ‘.c’ file is used automatically in this way, it is also automatically added to the list of prerequisites. We can therefore omit the ‘.c’ files from the prerequisites, provided we omit the recipe.
```
objects = main.o kbd.o command.o display.o \
          insert.o search.o files.o utils.o

edit : $(objects)
        cc -o edit $(objects)

main.o : defs.h
kbd.o : defs.h command.h
command.o : defs.h command.h
display.o : defs.h buffer.h
insert.o : defs.h buffer.h
search.o : defs.h buffer.h
files.o : defs.h buffer.h command.h
utils.o : defs.h

.PHONY : clean
clean :
        rm edit $(objects)
```
### Rules for Cleaning the Directory
* How to delete all the object files and executables so that the directory is ‘clean’.?
```
clean:
        rm edit $(objects)
```
* In practice, we might want to write the rule in a somewhat more complicated manner to handle unanticipated situations
```
.PHONY : clean
clean :
        -rm edit $(objects)
```
* This prevents make from getting confused by an actual file called clean and causes it to continue in spite of errors from rm.
* **A rule such as this should not be placed at the beginning of the makefile, because we do not want it to run by default!** :hibiscus::cupid::revolving_hearts:
* **Thus, in the example makefile, we want the rule for edit, which recompiles the editor, to remain the default goal**
* **Since clean is not a prerequisite of edit, this rule will not run at all if we give the command ‘make’ with no arguments.**
* In order to make the rule run, we have to type **‘make clean’.**

* ‘#’ in a line of a makefile starts a comment.

 ### What Name to Give Your Makefile
 * By default, when make looks for the makefile, it tries the following names, in order: **GNUmakefile, makefile and Makefile**
 * If you want to use a nonstandard name for your makefile, you can specify the makefile name with the ‘-f’ or ‘--file’ option.


### Others things to know
```
CC=gcc
CFLAGS=-I.

hellomake: hellomake.o hellofunc.o
     $(CC) -o hellomake hellomake.o hellofunc.o
```
* we've defined some constants CC and CFLAGS. It turns out these are special constants that communicate to make how we want to compile the files hellomake.c and hellofunc.c.
* In particular, the macro CC is the C compiler to use, and CFLAGS is the list of flags to pass to the compilation command.
* **By putting the object files--hellomake.o and hellofunc.o--in the dependency list and in the rule, make knows it must first compile the .c versions individually, and then build the executable hellomake**.
```
CC=gcc
CFLAGS=-I.
DEPS = hellomake.h

%.o: %.c $(DEPS)
	$(CC) -c -o $@ $< $(CFLAGS)

hellomake: hellomake.o hellofunc.o
	$(CC) -o hellomake hellomake.o hellofunc.o
```
* This addition first creates the macro DEPS, which is the set of .h files on which the .c files depend.
* Then we define a rule that applies to all files ending in the .o suffix.
* The rule says that the .o file depends upon the .c version of the file and the .h files included in the DEPS macro.
* The rule then says that to generate the .o file, make needs to compile the .c file using the compiler defined in the CC macro.
* The `-c` flag says to generate the object file, the `-o $@` says to put the output of the compilation in the file named on the left side of the `:`, the `$<` is the first item in the dependencies list, and the `CFLAGS` macro is defined as above

* As a final simplification, let's use the **special macros `$@` and `$^`, which are the left and right sides of the :, respectively**, to make the overall compilation rule more general.
* In the example below, all of the include files should be listed as part of the macro DEPS, and all of the object files should be listed as part of the macro OBJ.
```
CC=gcc
CFLAGS=-I.
DEPS = hellomake.h
OBJ = hellomake.o hellofunc.o

%.o: %.c $(DEPS)
	$(CC) -c -o $@ $< $(CFLAGS)

hellomake: $(OBJ)
	$(CC) -o $@ $^ $(CFLAGS)
```
