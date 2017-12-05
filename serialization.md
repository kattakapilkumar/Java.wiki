# Serialization
      1)Introduction,
      2)Object Graphs in Serialization,
      3)Customized Serialization,
      4)serialization w.r.t Inheritance.
      5)Externalization,
      6)SerialVersionUID.

## 1) Introduction
### _Serialization_: The process of writing state of an object to a file is called serialization.But strictly speaking it is the process of converting an object from java supported form into either file supported form (or) network supported form.

 
1) By using "**ObjectOutputStream**" and  "**FileOutputStream**" classes we can achieve (or) implement serialization.
     
         object(obj1) ->  --->> OOS.writeObject(obj1) or FOS  --->> -> any file format or network format.

### _Deserialization_: The process of reading state of an object from the file is called Deserialization.But strictly speaking it is the process of converting an object from either file supported form (or) network supported form into java supported form.


1) By using "**ObjectInputStream**" and "**FileInputStream**" classes we can implement or achieve Deserialization.

      object(obj2)  <-  <<--- OIS.readObject(obj2) or FIS  <<---  <-- any file format or network format.

**_Transient keyword (or) Modifier:_**  
1)Transient modifier applicable only for variables,but not for methods and classes.
2)At the time of serialization,if we don't want to save value of a particular variable to meet security constraints then we should declare that variable as transient.
3)while performing serialization JVM ignores the value of original value of transient variable and save default value to the file.
            Hence,transient means not to serialize.

_**Transient vs static:**_
_**Final vs Transient:**_
### --------------------------------------------------------------------------------------|    
### |   Declaration            |    output                                                |
### |-------------------------------------------------------------------------------------|
### | int i=10                 |      10..............20                                  |                     
### | int j=20                 |                                                          |
### _______________________________________________________________________________________                                                       |                          |                                                          |
### |                          |                                                          |
### |                          |                                                          |
###  ----------------------------------------------------------------------------------- 


_**order of object in serialization**_
## 2)Object Graphs in serialization
## 3)Customized Serialization







