# About this Example
The design represents a general design for components.  
A concrete component that can be considered and tested on its own.  
The component depends only on abstractions  
that represent the required environment of the component.

In this example, we assume a concrete component  
that is responsible for one thing in the sense of the Single Responsibility Principle
and delegates everything else to its environment.

# Polymorphism
Polymorphism is based on abstractions.  
Collaboration is always based on a contract (design by contract).  
The design has the Open Closed Principle OCP as its goal.  
This means that the component can be used in different environments without having to be changed

[Dynamic Polymorphism](https://github.com/GerdHirsch/Cpp-TemplateBasics/wiki/Dynamic-Polymorphism)

[Static Polymorphism](https://github.com/GerdHirsch/Cpp-TemplateBasics/wiki/Static-Polymorphism)


## Dynamisation of static polymorphism

With a simple adapter we can easily dynamise template-based design without changing the existing classes.  
Only the application looks slightly different.

You need an abstract base class  
that defines the interface expected by the component as virtual functions   
and an adapter template that inherits from this base class.   
The template parameter of the adapter in turn represents the abstraction of the variants.    
The adapter delegates the messages of the component to these.

The component is instantiated with the abstract base class during application.   
This is ensured by overloading the createComponent function with an adapter pointer.   
Each adapter and thus any variant can be exchanged at runtime.

The interesting thing about this design is   
that all components are completely independent of each other.   
The overhead is no greater than with "normal" dynamic polymorphism   
because only the operations of the adapter are virtual   
and the methods of the implementations can be inlined.

One might be inclined to use this design in general.   
This is also an example of how more properties can be added to a class non-invasively.  

![DynamisedStaticPolymorphism](https://github.com/GerdHirsch/Cpp-TemplateBasics/blob/master/DynamicVSStaticPolymophism/Diagrams/DynamisedStaticPolymorpism.png)

see the [C++ Implementation of the Example](https://github.com/GerdHirsch/Cpp-TemplateBasics/blob/master/DynamicVSStaticPolymophism/src/Adapter.hpp)   
and the [usage](https://github.com/GerdHirsch/Cpp-TemplateBasics/blob/master/DynamicVSStaticPolymophism/src/DemoDynamisedStaticPolymorphism.cpp)
