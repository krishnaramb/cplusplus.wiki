### Introduction
* The very important documentation of java [https://www3.ntu.edu.sg/home/ehchua/programming/java/JavaNativeInterface.html](https://www3.ntu.edu.sg/home/ehchua/programming/java/JavaNativeInterface.html)

* The Java Native Interface (JNI) is a Java layer that allows Java code running in the Java Virtual Machine (JVM) to call and be called by native applications and libraries written in other languages, such as C, C++, and assembly.
* Developers use the JNI to write native methods to handle situations when an application cannot be written entirely in Java, such as when the standard Java class library does not support the platform-dependent features or program library





### JNI Basics
* JNI defines the following **JNI types in the _native system_** 👊 🍀 🌺  that correspond to Java types:
  - **Java Primitives:** _jint, jbyte, jshort, jlong, jfloat, jdouble, jchar, jboolean for Java Primitive of int, byte, short, long, float, double, char and boolean, respectively_
  - **Java Reference Types**:
    - **jobject**  👊 for **java.lang.Object**. It also defines the following sub-type
    - jclass for java.lang.Class
    - jstring for java.lang.String.
    - jthrowable for java.lang.Throwable
    - jarray for Java array.
  **Java array is a reference type with eight primitive array and one Object array. Hence, there are eight array of primitives jintArray, jbyteArray, jshortArray, jlongArray, jfloatArray, jdoubleArray, jcharArray and jbooleanArray; and one object array jobjectArray**


* **The native functions receives argument in the above JNI types and returns a value in the JNI type (such as jstring, jintArray)** 🌺

* **However, native functions operate on their own native types (such as C-string, C's int[])**. Hence, there is a need to convert (or transform) between **JNI types and the native types**.

* **The native programs:**
  - [x] Receive the arguments in JNI type (passed over by the Java program).
  - [x] For reference JNI type, convert or copy the arguments to local native types, e.g., jstring to a C-string, jintArray to C's int[], and so on. Primitive JNI types such as jint and jdouble do not need conversion and can be operated directly.
  - [x] Perform its operations, in local native type.
  - [x] Create the returned object in JNI type, and copy the result into the returned object.
  - [x] Return.



### How the JNI works
* In the JNI, native functions are implemented in a separate .c or .cpp file. (C++ provides a slightly cleaner interface with the JNI.)
* **When the JVM invokes the function, it passes a JNIEnv pointer, a jobject pointer, and any Java arguments declared by the Java method**🍀
* A JNI function may look like this:
  ```java
  JNIEXPORT void JNICALL Java_ClassName_MethodName
    (JNIEnv *env, jobjectobj)

  {
      //Method native implemenation

  }
  ```
* The `env` pointer is a structure that contains the interface to the JVM. It includes all of the functions necessary to interact with the JVM and to work with Java objects.
* Example JNI functions are converting native arrays to and from Java arrays, converting native strings to and from Java strings, instantiating objects, throwing exceptions, etc
* To be more formal, **native code accesses JVM features by calling JNI functions, which are available through an interfacepointer (this is a pointer to a pointer)** 💘. **This pointer points to an array of pointers, each of which points to an interface function** 👊
* Every interface function is at a predefined offset inside the array. **Native methods receive the JNI interface pointer as an argument** 💓
* **The JVM is guaranteed to pass the same interface pointer to a native method when it makes multiple calls to the native method from the same Java thread**
* However, **a native method can be called from different Java threads**, and therefore may receive different JNI interface pointers.

* **Native methods are loaded with the `System.loadLibrary` method**

* In the following example, the class initialization method loads a **platform-specific native library** in which the native method `f` is defined

  ```java
  packagepkg;  

  class Cls {
       native double f(inti, String s);
       static {
           System.loadLibrary("pkg_Cls");
       }
  }
  ```

* The argument to `System.loadLibrary`is a library name chosen arbitrarily by the programmer. The system follows a standard, platform-specific approach to convert the library name to a native library name
  - For example, a Solaris system converts the name `pkg_Cls` to `libpkg_Cls.so`, while a `Win32` system converts the same `pkg_Cls` name to `pkg_Cls.dll`

* Dynamic linkers resolve entries based on their names. A native method name is concatenated from components, which include: the prefix `Java_`, a mangled fully-qualified class name, and a mangled method name.



### Data type mapping
* Primitive types, such as integers, characters, and so on, are copied between Java and native code. Arbitrary Java objects, on the other hand, are passed by reference.

* This table below shows the mapping of types between Java and native code. These types are interchangeable.
* You can use `jint` where you normally use an `int`, and vice-versa without any typecasting required.
* However, mapping between Java Strings and arrays to native strings and arrays is different. If you use a `jstring` where a `char *` would be, your code could crash the JVM.

* This is an example of how you should work correctly with strings:

```java
JNIEXPORT void JNICALL Java_ClassName_MethodName
  (JNIEnv *env, jobjectobj, jstringjavaString)

{
    //Get the native string from Java string
    const char *nativeString = env->GetStringUTFChars(env,javaString, 0);
    printf("%s", nativeString);
    env->ReleaseStringUTFChars(env,javaString, nativeString);

}
```
* **You always manipulate Java objects using the interface pointer `env`** 👊
