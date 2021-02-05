# Polymorphism
Polymorphism is based on abstractions. 
In this example, we assume a concrete component   
that is responsible for one thing Single Responsibility Principle SRP   
and delegates everything else to its environment.  
The collaboration is always based on a contract (design by contract).  
The design has the Open Closed Principle OCP as its goal.  
## Dynamic Polymorphism
One type of polymorphism in C++ is called dynamic polymorphism. It is based on base classes with virtual functions.
The abstraction is represented as a base class.
![Dynamic Polymorphism](https://github.com/GerdHirsch/Cpp-TemplateBasics/blob/master/DynamicVSStaticPolymophism/Diagrams/Dynamic.png)
## Static Polymorphism
Another type is static polymorphism and is based on template parameters. The abstraction is represented as a template parameter.
![Static Polymorphism](https://github.com/GerdHirsch/Cpp-TemplateBasics/blob/master/DynamicVSStaticPolymophism/Diagrams/Static.png)