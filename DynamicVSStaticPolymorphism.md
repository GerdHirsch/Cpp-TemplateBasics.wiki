# Polymorphism
Polymorphism is based on abstractions.  
In this example, we assume a concrete component   
that is responsible for one thing Single Responsibility Principle SRP   
and delegates everything else to its environment.  
The collaboration is always based on a contract (design by contract).  
The design has the Open Closed Principle OCP as its goal.  
This means that the component can be used in different environments without having to change it.
## Dynamic Polymorphism
One type of polymorphism in C++ is called dynamic polymorphism.  
It is based on base classes with virtual functions.  
The abstraction is represented as a base class.   
This design is necessary if the environment must be exchangeable at runtime.

![Dynamic Polymorphism](https://github.com/GerdHirsch/Cpp-TemplateBasics/blob/master/DynamicVSStaticPolymophism/Diagrams/Dynamic.png)

The disadvantage is a small runtime and memory requirement overhead.
## Static Polymorphism
Another type is static polymorphism and is based on templates.  
The abstraction is represented as a template parameter.   
This design can be selected if the environment variant can be selected at compile time
![Static Polymorphism](https://github.com/GerdHirsch/Cpp-TemplateBasics/blob/master/DynamicVSStaticPolymophism/Diagrams/Static.png)

The advantage is that there is no overhead in terms of memory or runtime.  
Even function calls can be avoided by inline.   
The disadvantage is that no other implementation can be chosen at runtime.
## Dynamisation of static polymorphism
But what to do when the decision for templates has been made and subsequently some use cases arise
that make it necessary to exchange the implementations at runtime?