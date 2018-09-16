### Why libraries are used
* Libraries employ a software design also known as **"shared components"** or **"archive libraries"**, which groups together multiple compiled object code files into a single file known as a library
* Typically C functions/C++ classes and methods which can be shared by more than one application are broken out of the application's source code, compiled and bundled into a library.
* **The C standard libraries and C++ STL are examples of shared components which can be linked with your code**
* **The benefit is that each and every object file need not be stated when linking because the developer can reference the library collective**
* Benefits include:
**Component reuse:** update one library, shared resource takes up less disk space.

### Linux Library Types:
* There are two Linux C/C++ library types which can be created:

  * **Static libraries (`.a`):** Library of object code which is linked with, and becomes part of the application.
  * **Dynamically linked shared object libraries (`.so`):** There is only one form of this library but it can be used in two ways.
    * **Dynamically linked at run time.** The libraries must be available during compile/link phase. The shared objects are not included into the executable component but are tied to the execution.
    * Dynamically loaded/unloaded and linked during execution (i.e. browser plug-in) using the **dynamic linking loader system functions**

### Library naming conventions:
* Libraries are typically named with the prefix **"lib"**:cuid:. This is true for all the C standard libraries. * When linking, **the command line reference to the library will not contain the library prefix or suffix**:hibiscus::revolving_hearts::cupid:
* Consider the following compile and link command:
  ```
  gcc src-file.c -lm -lpthread
  ```
* The libraries referenced in this example for inclusion during linking are the _math library_ ("**m**") and the _thread library_ (**"pthread"**). They are found in `/usr/lib/libm.`a and `/usr/lib/libpthread.a`.
* The GNU compiler now has the command line option `-pthread` while older versions of the compiler specify the pthread library explicitly with "`-lpthread`". Thus now you are more likely to see `gcc src-file.c -lm -pthread`

### Static Libraries: (.a)
* **How to generate a static library (object code archive file)**
* How to generate a static library (object code archive file):

* **Compile:** `cc -Wall -c ctest1.c ctest2.c`
* **Compiler options:**
  * `-Wall`: include warnings. See man page for warnings specified.
* **Create library** "`libctest.a`":`ar -cvq libctest.a ctest1.o ctest2.o`
* **List files in library:** `ar -t libctest.a`
* **Linking with the library:**
  * `cc -o executable-name prog.c libctest.a`
  * `cc -o executable-name prog.c -L/path/to/library-directory -lctest`

### extra notes
* [http://man7.org/tlpi/code/BUILDING.html](http://man7.org/tlpi/code/BUILDING.html)
