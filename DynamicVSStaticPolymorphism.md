# Polymorphism
Polymorphism is based on abstractions.  
In this example, we assume a concrete component   
that is responsible for one thing (Single Responsibility Principle SRP)   
and delegates everything else to its environment.  
The collaboration is always based on a contract (design by contract).  
The design has the Open Closed Principle OCP as its goal.  
This means that the component can be used in different environments without having to be changed
## Dynamic Polymorphism
One type of polymorphism in C++ is called dynamic polymorphism.  
It is based on base classes with virtual functions.  
The abstraction is represented as a base class.   
This design is necessary if the environment must be exchangeable at runtime.

![Dynamic Polymorphism](https://github.com/GerdHirsch/Cpp-TemplateBasics/blob/master/DynamicVSStaticPolymophism/Diagrams/Dynamic.png)

see the [C++ Implementation of the Example](https://github.com/GerdHirsch/Cpp-TemplateBasics/blob/master/DynamicVSStaticPolymophism/src/DynamicPolymorphism.hpp)   
and the [usage](https://github.com/GerdHirsch/Cpp-TemplateBasics/blob/master/DynamicVSStaticPolymophism/src/DemoDynamicPolymorphism.cpp)   
The disadvantage is a small runtime and memory requirement overhead.
## Static Polymorphism
Another type is static polymorphism and is based on templates.  
The abstraction is represented as a template parameter.   
This design can be selected if the environment variant can be selected at compile time
![Static Polymorphism](https://github.com/GerdHirsch/Cpp-TemplateBasics/blob/master/DynamicVSStaticPolymophism/Diagrams/Static.png)

see the [C++ Implementation of the Example](https://github.com/GerdHirsch/Cpp-TemplateBasics/blob/master/DynamicVSStaticPolymophism/src/StaticPolymorphism.hpp)   
and the [usage](https://github.com/GerdHirsch/Cpp-TemplateBasics/blob/master/DynamicVSStaticPolymophism/src/DemoStaticPolymorphism.cpp)   
The advantage is that there is no overhead in terms of memory or runtime.  
Even function calls can be avoided by inline.   
The disadvantage is that no other implementation can be chosen at runtime.
## Dynamisation of static polymorphism
But what to do when the decision for templates has been made   
and subsequently some use cases arise that make it necessary to exchange the implementations at runtime?

We don't want to throw the whole design overboard and make everything more or less new.  
With a simple adapter, it is possible to exchange the previous implementations at runtime.  
This is also an example of how more properties can be added to a class non-invasively.  

![DynamisedStaticPolymorphism](https://github.com/GerdHirsch/Cpp-TemplateBasics/blob/master/DynamicVSStaticPolymophism/Diagrams/DynamisedStaticPolymorpism.png)

With this design, there is no greater overhead than with "normal" dynamic polymorphism.
But the individual components are much better decoupled.   
This leads to the consideration of choosing this design in general.

see the [C++ Implementation of the Example](https://github.com/GerdHirsch/Cpp-TemplateBasics/blob/master/DynamicVSStaticPolymophism/src/Adapter.hpp)   
and the [usage](https://github.com/GerdHirsch/Cpp-TemplateBasics/blob/master/DynamicVSStaticPolymophism/src/DemoDynamisedStaticPolymorphism.cpp)
