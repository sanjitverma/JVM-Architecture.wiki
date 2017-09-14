Welcome to the JVM-Architecture wiki!

# JVM-Architecture
Internal Architecture of JVM

When we say JVM, then it refers to three concepts :

1)JVM Specification
2)JVM Concrete Implementation
3)Running instance of JVM

A common architecture of JVM would be depicted by the following diagram.
![](http://www.artima.com/insidejvm/ed2/images/fig5-1.gif)

Here we have different blocks representing different components in JVM.
1. Class Loader Module
2. Method Area
3. Java Stack
4. Heap
5. Native Method Stack
6. Execution Engine
7. Native Method Interface
Native Method Example:


`Main.java`
`public class Main {`
`    public native int intMethod(int i);`
`    public static void main(String[] args) {`
`       System.loadLibrary("Main");`
`        System.out.println(new Main().intMethod(2));`
`    }`
`}`


`Main.c:`
`#include <jni.h>`
`#include "Main.h"`

`JNIEXPORT jint JNICALL Java_Main_intMethod(`
`    JNIEnv *env, jobject obj, jint i) {`
` return i * i;`
`}`


`Compile and run:`

`javac Main.java`
`javah -jni Main`
`gcc -shared -fpic -o libMain.so -I${JAVA_HOME}/include \`
`  -I${JAVA_HOME}/include/linux Main.c`
`java -Djava.library.path=. Main`
`Output:`

`4`



