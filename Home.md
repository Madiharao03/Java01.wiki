Assignment..........Java<br>
RollNo..............1572203<br>
Name................Madiha Nisar<br>

# QNO1: What is Class in Java?# 
Classes in Java:
A class is a blue print from which individual objects are created.When a class is created..firstly write write keyword CLASS then write a Class name and curely brackets.Class name is not a reserve word.
An example of a class is given below:<br>
## Example of Class:
public class Dog{<br>
   String breed;<br>
   int ageC<br>
   String color;<Br>

   void barking()<br>
   }<br>
   
   void hungry(){<br>
   }<br>
   
   void sleeping(){<br>
   }<br>
}<br>

# What is Difference between Local and class variable?# 
### Local variables: 
Variables defined inside methods, constructors or blocks are called local variables. The variable will be declared and initialized within the method and the variable will be destroyed when the method has completed.
### Class variables: 
Class variables are variables declared with in a class, outside any method, with the static keyword.
# What is Constructor?
## Constructors:
Every class has a constructor. If we do not explicitly write a constructor for a class the Java compiler builds a default constructor for that class.
Each time a new object is created, at least one constructor will be invoked. The main rule of constructors is that they should have the same name as the class. A class can have more than one constructor.<br>
Example of a constructor is given below:<br>
### Example of constructor:

public class Java{<br>
   public Java(){<br>
   }<br>

   public Java(String name){<br>
      // This constructor has one parameter, name.<br>
   }<br>
}<br>
# What is getter and setter in java?

The public setXXX() and getXXX() methods are the access points of the instance variables of the EncapTest class. Normally, these methods are referred as getters and setters. Therefore any class that wants to access the variables should access them through these getters and setters.
# What is Java Acess modifier?
## Private Access Modifier:
Methods, Variables and Constructors that are declared private can only be accessed within the declared class itself.
Private access modifier is the most restrictive access level. Class and interfaces cannot be private.
Variables that are declared private can be accessed outside the class if public getter methods are present in the class.
Using the private modifier is the main way that an object encapsulates itself and hide data from the outside world.
### Example:<br>
public class java {<br>
   private String a;<br>
   public String getA() {<br>
      return this.a;<br>
   }<br>
   public void setA(String xyz) {<br>
      this.a = xyz;<br>
   }<br>
}<br>
## Public Access Modifier:
A class, method, constructor, interface etc declared public can be accessed from any other class. Therefore fields, methods, blocks declared inside a public class can be accessed from any class belonging to the Java Universe.
However if the public class we are trying to access is in a different package, then the public class still need to be imported.
Because of class inheritance, all public methods and variables of a class are inherited by its subclasses.
### Example:
public class java{<br>

   private int a;<br>
   private String b;<br>
   private String c;<br>

   public int getA(){<br>
      return a;<br>
   }<br>

   public String getB(){<br>
      return b;<br>
   }<br>

   public String getC(){<br>
      return c;<br>
   }<br>

   public void setA( int 9){<br>
      a = 9;<br>
   }<br>

   public void setB(String "World"){<br>
      b = "World";<br>
   }<br>

   public void setC( String "Hello" ){<br>
      c = "Hello";<br>
   }<br>
}<br>
## Potected Acess Modifier
It is very similar to a private member but it provided one additional benefit that they can be accessed in child classes which are called derived classes.
# Assignment
Public Class WhyJava{<br>
Int a=12;<br>
string b="hi";<br>
boolean c=false;<br>
WhyJava(string b){<br>
this.b=b;<br>
}<br>
WhyJava(int a,string b){<br>
this.a=a;<br>
this.b=b;<br>
}<br>
public boolean getC();{<br>
return c;<br>
}<br>
public void setC(boolean true){<br>
this.c=true;<br>
}<br>
public static void main(string[] args){<br>
WhyJava i=new WhyJava(12, "hello");<br>
WhyJava j=new WhyJava("nothing");<br>
system.out.print(i.getA);<br>
system.out.print(j.getB);<br>
}<br>






