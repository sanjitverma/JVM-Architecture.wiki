When JVM loads any class/Interface then it creates an instance of java.lang.Class for each type(classes/interface and even primitive java data types like boolean, byte, char, short, int, long, float, and double) it loads. 

All instances of the same class share the same java.lang.Class object and you can obtain the Class object by calling the getClass() method of the object class.

Three ways to create and instance of java.lang.Class.

1) Class.forName("Name of the class")
2) Object.getClass()
3) AnyClass.class

The instance of java.lang.Class provides lots of utility method to access the metadata of a class.
https://www.ibm.com/developerworks/library/j-dclp1/index.html for class loading

