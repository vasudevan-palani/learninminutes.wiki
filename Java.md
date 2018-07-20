### Identifier Rules
  - Any variable is valid unless it is below
    - doesnt start with a digit
    - doesnt start with a special character ( except _ and $ )
  - Normally by convention, Class would be a noun and Interface would be a Adjective
	Eg : Person as a Class, Runnable as an Interface
	A class name can itself be a variable, however a primitive type cannot
	Example :
?
1	Person Person = new Person(); // is a valid statement
2	int int = 12; // will not compile
Access Specifiers
	There are 4 types of access
	• Private : the scope is within the class
	• Protected : the scope is restricted to the package and its own subclass, even if the subclass is in different package
	• Default ( with no access specifier ) : the scope is restricted to the package and its own subclass, only if the subclass is in same package
	• Public : Access to all
Important points
	• A class can be marked only as public, abstract, final and default, it cannot be private and protected
	• A public class should have the same file name
	• A single file can have more than one class, but can only one public
Import - Important notes
	• the import statement should have atleast more than 1 folder in namespace, example, import java.lang.*; is valid, however, import java.*; // would not work even though it will compile
	• the import static should be always "import static" cannot be "static import"
	• During the generation of bytecode, the class names will be replaced with full namespace, so the import statements are not for runtime. It saves some keystrokes
	• If import static creates Ambiguous members, it would result in compilation errors.
On Main method
	• Main method can be overloaded
	• the JVM calls only static public version of main
Abstract and Interface
	• An abstract class would contain methods which are declared abstract.
	• However, its not necessary for abstract class to have abstract methods, just marking a class abstract ensures it cannot be instantiated.
	• Interface is by default, public and abstract. Even if its not marked explicit.
	• All methods in the interface is also public and abstract
	• Interface cannot be marked final or static
	• Interface constants are always public static final.
Non Access modifier
	• final : If applied to class, it cannot be subclassed, If applied to methods, it will not be inherited, it applied to attributes, they are constants. This can be applied to arguments within the methods as well.
	• abstract : It can be applied to class, methods, but not to members and function arguments.
	• transient : can be applied only to class members, marking a method transient will avoid serializing those variables.
	• synchronized : can be applied only to methods, or on a object Eg : synchronized ( object ) {}, When applied, the block of code of thread safe.
	• native : only to methods, it is used to have implementation of the method defined in another language.
	• strictfp : can be applied to methods only, ensures IEEE 754 floating point standard is used inside the methods.
Var args
	• It is represented with (...)
	• A method can have more than 1 var-arg but all of it should be at the end
Constructors
	• It cannot be final and static
	• It cannot have a return type
	• It can be however be private
	• It should be of the same name as class
Data types
	• byte - 1
	• short - 2
	• int - 4
	• long - 8
	• float - 4
	• double - 8
Memory
	• Objects are always created in heap rather than stack.
	• Primitives are mostly local variables and are stored in stack. Primitives as class members are stored in heap along with the object.
	• Final variables of object are references to memory, only the final variable cannot be reassigned, however the object as such which is in heap can be modified.
	• Transient variables are skipped during the serialization of the java object.
	• volatile variables are retrieved from main memory instead of cpu cache so that any changes to the object are available immediately to other threads
	• finalize() on the object will called when the object is going to be garbage collected
	• To request JVM to garbage collect, use Runtime().getRuntime().gc();
	• To make a object eligible for garbage collection
	• Nulling a reference
	• Reassigning a reference
	• Isolating a reference ( as each object contains the reference to each other )
	• Garbabge collector will not invoke finalize for second time if finalize makes the object ineligible for garbage collection.
Enumeration
The syntax of enum is enum CoffeeSize (BIG,SMALL); The semi-colon is optional in case of enum.
Enumeration is actually a special type of object. Below example can give you an idea
?
1	enum CoffeeSize{
2	    BIG(8),HUGE(10),OVERWHELMING(16){
3	        public String getLidCode(){
4	            return "A";
5	        }
6	    };
7	 
8	    CoffeeSize(int ounces){
9	        this.ounces = ounces;
10	    }
11	    private int ounces;
12	    public int getOunces(){
13	        return ounces;
14	    }
15	    public String getLidCode(){
16	        return "B";
17	    }
18	};
Instance and Static Initialization
?
1	package com.vasu.tracfone.interview.package1;
2	 
3	public class MyTest {
4	    MyTest(){
5	        System.out.println("MyTest constructor");
6	    }
7	     
8	    public static void main(String[] args) {
9	        new MyTest2();
10	    }
11	}
12	 
13	class MyTest2 extends MyTest{
14	    MyTest2(){
15	        System.out.println("MyTest2 constructor");
16	    }
17	    {
18	        System.out.println("in instance init");
19	    }
20	    static
21	    {
22	        System.out.println("In static int");
23	    }
24	}
The output of the above is 
In static int
MyTest constructor
in instance init
MyTest2 constructor
Inheritance and polymorphism
Overriding and Overloading
	• Overriding is a situation where the method in super class is rewritten in subclass with different functionality retaining the method signature as it is.
	• Overloading is a situation where we define many methods with same name but different signatures in terms of arguments to accept many version of inputs.
	• Overriding method cannot have a more restrictive access specifier.
	• Overriding method can return a subclass of the object returned in super class method. This is called Co-Variants.
	• Overridden method should have the same argument list.
	• Overloading method should not have same arguments, it should differ.
	• Overloading method cannot exist if they differ only by their return type.
	• An overriding method can exist without any throws clause even though parent method has. Throwing none is considered a subset of throwing errors/exceptions.
	• An overriding method if declares throwable it cannot throw a broder version of the exceptions, however it can narrow down.
	• static and final methods cannot be overriden
	• To invoke super class version of the method, use super."method()"
Constructor
	• Constructors are never inherited.
	• In case no constructor defined, compiler gives a no-arg constructor
	• In case a super class has a constructor but not a no-arg, super with arguments needs to be invoked from the constructor of the subclass
	• recursive constructors will result in compilation error
Variables
	• Binary : prefixed with 0b
	• octal : prefixed with 0
	• hex : prefixed with 0x
	• float : suffix with f
	• long : suffix with l
	• double : suffix with D
	• char : Eg : '\U004E' 16 bit unicode value
Initialization
	• Instance members are initialized with default values
	• byte,short,int,long = 0
	• float, double = 0.0
	• boolean = false
	• char = '\u0000'
	• object = null
	• array = null ( array is an object, Eg an int array is of class Name [I )
	• local variables cannot be initialized.
	• array of objects will be initialized with null.
Operators
	• ++,--,*,/,%,==,>,<,>=,<=,!=, instance of
	• the == operator compares the references where as equals method which is inherited from object has default implementation as in ==, however, it can be overridden to compare the contents of two objects, Eg "String"
String, StringBuilders, StringBuffers
	• String : Immutable object
	• StringBuilder : Thread un safe version and a mutable object
	• StringBuffer : Mutable object which is thread safe so that it cant be used for high performance
	• the methods on these objects which has both startIndex and endIndex
	• startIndex always starts from 0
	• endIndex is always a number which is excluded , eg substring(2,5) will return chars from 2,3,4 but not 5
Array & Multi dimensional arrays
	• int[] x, int x[] are legal
	• int[5] x is illegal
	• int [][] x = new int[4][] is legal
	• initialized as int [] x = {1,2,3,4}
	• int[][]x = {{1,2,3},{5,6}}
Data structures
List
	• Lists are order structures which are normally access through indexes
	• Implementations of Lists include ArrayList, Vector etc.
	• Difference between Vector and ArrayList is that, ArrayList is not thread safe where as Vector is.
	• Lists can include duplicate items this being its main importance when compared to Set
	• LinkedList does have relation between the current item to its previous and next in the collection.
Set
	• Set being a sibling to List, cannot include duplicate items. However can contain one null.
	• LinkedSet stored the objects in the order of insertion.
	• HashSet : It uses Hashes to store the objects
	• TreeSet : It uses Navigable map inside, the collection stores the objects in naturally ( asc ) sorted order. TreeMap cannot contain null as it uses equals method on it.

Map
	• Map has a key and a value
	• HashMap uses hashCode to consider as key and stores the objects.
	• TreeMap stores the object in sorted order.
	• HashTable is a synchronized version of HashMap
	HashMap and HashTable are the only objects which return enum for iterations. Others can iterated using an iterator

Queue
	• Queue is an object which can be used to add and remove objects from it.
	• has methods like peek poll remove.
	• BlockingQueue can be used for inter thread communication. A thread when does dequeue on BlockingQueue, it blocks until something is available.
Control statements
	• From Java SE 7, strings are allowed in switch statement
	• If statements cannot contain 'continue' and 'break'
	• other datatypes which can be inside switch are char,byte,short,int,enum
	• In case :, only final variables can be used
	• break and continue can have labels
Exceptions
	• A try statement should have either catch or finally
	• Two class extend Throwable, they are Error and Exception
	• RuntimeException wich is derived from Exception need not be in throws declaration and be caught
	• In catch clause the subclass should come first than the superclass, else it will not compile
Assertions
	• Introduced in Java 1.4
	• to compile use javac -source 1.4
	• to ignore assertions, use javac -source 1.3
	• the syntax of assertions is
	• assert(expression)
	• assert(expression):"String here which will be thrown"
	• To enable assertion, java -ea <class file>
	• To disable assertion, java -da <class file>
	• selective enabling , java -ea -da:<class or package>
Multi catch
	• Syntax is
	?
	1	try{
	2	     
	3	}catch(SQLException | IOException e){
	4	     
	5	}
	• The exceptions in multi-catch cannot belong to same hierarchy
	• the exception parameter in multi catch is final, which cannot be assigned
try with resource
	• Syntax is
	?
	1	try(Reader reader = new BufferedReader(new FileReader(file))){
	2	     
	3	}
	• this syntax need not have a catch or finally block
	• The only object which can go as arguments to try are which implement Autoclosable
	• Closable can throw only IOException or RuntimeException, however Autoclosable can throw any exception
	• Autoclosable's close() method has to be idempotent ( one which gives results no matter how many times its run)
	• if there are more than one resource, its closed in the reverse order of creation
	• if the close() method itself throws exception then it is available in e.getSuppressed()
Locale
	• There are some objects which use locale by default, Example : DateFormat
	• Situations where we want different behaviours based on language and location is known as localization.
	• Locale class is used to store the localization information.
	• Locale object can be created using Locale(String language) or Locale(String language, String country)
Reg Ex
	• \d : Is a digit, \D : is a non-digit
	• \s : Whitespace, \S : non-white space
	• \w : a word, \W : non word char
	• \b : a word boundary, \B : a non word boundary
Tokenizing String
	• String.split() can be used to tokenize strings which return an array of Strings
	• Scanner is best used for tokenizing strings directily in primitive formats
	• out.format and printf formats the string
Resource Bundle
	• Resource bundle is a set of key value pairs which can be loaded for localization purpose.
	• ResourceBundle along with Locale can be used to localize the application for language and country.
	• To load a resource bundle, we can use
	?
	1	Locale locale = new Locale("en","US");
	2	ResourceBundle rb = ResourceBundle.getBundle("Labels",locale);
	3	String hellostring = rb.getString("hello");
	The above code will return the value for key 'hello' from resource bundle Labels_en_US.properties.
Java Resource Bundle
	• Resource bundles can be created from the java code as well, shown below
	?
	1	public class Labels_en_CA extends ListResourceBundle{
	2	    Object[][] getContents(){
	3	        //Should return array of array of Strings as in a properties file
	4	    }
	5	}
	JVM looks for a Java class names "Labels_en_CA" before a properties file is searched when ResourceBundle is loaded.
IO/NIO
	• Common objects used in I/O are
	• File
	• FileReader
	• BufferedReader
	• FileWriter
	• BufferedWriter
	• PrintWriter
	• Console
	• PrintWriter is a wrapper for classes like FileWriter which has functions like printf, format etc
	• Newer version of File system management is called as NIO, which is actually java.nio package.
	• The important classes in nio are Path, Files, Paths, These are used to manage file system like
	• Create file
	• Create directory
	• Delete File/Directory
Design Patterns
	• Coupling : is a measure how closely two class files are related
	• Cohesive : is a measure how the design is made to ensure a focussed purpose of every class
	• Singleton : Existence of only one instance of the object
	• DAO : Data access object which has basically functions to do CRUD on the object with respect to database
	• Factory : Delegating the work of creation of object instances to another class
Object
	• The main functions which are inherited from Object are toString(), hashCode(), equals(), notify() and wait()
	• toString() : This method by default returns the object code ( a unique reference ). It can be overloaded to returning a string version of the object.
	• hashCode() : this method should return a unqiue value of the object based on its contents, This value is very much useful in HashMap, HashSet etc. A more linear distribution of hashcode for a particular object results in a faster storage and retreival from HashMap. A HashMap contains, buckets for every hashCode, Two objects can have a same hashCode, Inside every bucket, the hashmap searches for a particular object for retreival.
	• equals() : by default returns true if the references of two objects are equal, however, should be overridden to ensure proper sorting in cases of treeMap, treeSet etc.
	• wait() and notify() : This is used for thread synchronization, A thread can be made of wait on a particular object by calling wait(), once the object is ready, it can notify the threads to proceed by calling notify() or notifyAll(). A simple example demostrating wait() and notify() is given below
?
1	package com.vasu.test;
2	 
3	class PubSubBase {
4	    protected boolean DEBUG, INFO;
5	 
6	    protected enum Loglevel {
7	        DEBUG, INFO, WARN, FATAL
8	    }
9	 
10	    public PubSubBase() {
11	        DEBUG=false;
12	        INFO=true;
13	    }
14	     
15	    protected void log(Loglevel level, String msg) {
16	        if (level == Loglevel.DEBUG && this.DEBUG) {
17	            System.out.println("DEBUG : " + msg);
18	        }
19	        if (level == Loglevel.INFO && this.INFO) {
20	            System.out.println("INFO : " + msg);
21	        }
22	    }
23	 
24	}
25	 
26	public class Publisher extends PubSubBase implements Runnable {
27	 
28	    private Resource r;
29	    int count;
30	 
31	    @Override
32	    public void run() {
33	        try {
34	            while (true) {
35	                count++;
36	                Thread.sleep(2000);
37	                this.log(Loglevel.INFO, "Publisher " + count);
38	                this.log(Loglevel.DEBUG, "Publisher -> in synchronized");
39	                synchronized (r) {
40	                    r.set(count);
41	                    r.notify();
42	                }
43	                this.log(Loglevel.DEBUG, "Publisher -> out synchronized");
44	            }
45	 
46	        } catch (InterruptedException e) {
47	            e.printStackTrace();
48	        }
49	    }
50	 
51	    public static void main(String[] args) throws InterruptedException {
52	        Publisher b = new Publisher();
53	        Subscriber a = new Subscriber();
54	        Resource r = new Resource();
55	        b.setResource(r);
56	        a.setResource(r);
57	        Thread at = new Thread(a);
58	        Thread bt = new Thread(b);
59	        bt.start();
60	        at.start();
61	        Thread.sleep(4000);
62	        System.out.println(at.getState());
63	    }
64	 
65	    private void setResource(Resource r) {
66	        this.r = r;
67	 
68	    }
69	}
70	 
71	class Resource {
72	    private int a;
73	 
74	    synchronized public void set(int a) {
75	        this.a = a;
76	    }
77	 
78	    public int get() {
79	        return a;
80	    }
81	}
82	 
83	class Subscriber extends PubSubBase implements Runnable {
84	 
85	    private Resource r;
86	 
87	    @Override
88	    public void run() {
89	        try {
90	 
91	            while (true) {
92	                this.log(Loglevel.DEBUG, "Subscriber -> in synchronized");
93	 
94	                synchronized (r) {
95	                    r.wait();
96	                    System.out.println("Subscriber " + r.get());
97	                }
98	                this.log(Loglevel.DEBUG, "Subscriber -> out synchronized");
99	            }
100	        } catch (InterruptedException e) {
101	            e.printStackTrace();
102	        }
103	    }
104	 
105	    public void setResource(Resource r) {
106	        this.r = r;
107	    }
108	 
109	}
• The Thread goes to BLOCKED mode in case its waiting to get into a synchronized block.
• The Thread goes into WAITING mode in case its waiting on an object by calling wait()
• Thread goes to TIMED_WAIT mode in case of sleep(xxx);
• the equals method should have the below behaviour
• reflexive : x.equals(x)
• symmetric : x.equals(y) means y.equals(x)
• transitive : x->y->z, x->z
• consistent
• x.equals(null) returns false
• transient variables needs to be avoided in hashCode() method as these wont be serialized
• Difference between parameter and argument is, argument is value to a parameter.
Generics
• Generics are used to code with templates as in C++, Eg List<String> is a generics
• List<Parent> mylist = new ArrayList<Child> () will not work.
Inner classes
• Regular, Static, Anonymous & Method local
Regular
• Regular inner classes are the ones which are defined within a class as show below
?
1	class A{
2	    class B{
3	 
4	    }
5	}
• Here class B is inner class to class A.
• to create class B, the syntax is new A().new B();
• To access members of A, use A.this.<member>
Method local
• Classes which are defined within a method are called as method local.
• These classes are visible only within the method.
• Method local classes cannot use variables which are local variables within the method unless they are declared final.
Anonymous
• These can extend or implement an interface, but not both.
• Example
?
1	class A{
2	    public void test(){
3	        Runnable r = new Runnable(){
4	            public void run(){
5	                //Run code here
6	            }
7	        }
8	    }
9	}
10	 
11	class B{
12	    public void test(){
13	        A a = new A(){
14	            @Override
15	            public void test(){
16	                //Overriden method here
17	            }
18	        }
19	    }
20	}
• Can be in the argument too
Static
• Static classes are just like nested member
can be created like new A.B();