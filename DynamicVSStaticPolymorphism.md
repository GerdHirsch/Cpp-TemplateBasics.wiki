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

## Dynamic Polymorphism
One type of polymorphism in C++ is called dynamic polymorphism.  
This design is necessary if the environment must be exchangeable at runtime.

In dynamic polymorphism,
the component itself can be a normal class that contains pointers to the abstractions.

The abstractions are represented by base classes with virtual functions that are mostly pure virtual.   
The implementations can thus be exchanged at runtime, that is the advantage.  
The implementations represent different variants of the environment.  
The disadvantage of this is that  
objects of the Implementations require a larger amount of memory for the pointer to the virtual function table   
and a small runtime overhead for calling the virtual functions.

![Dynamic Polymorphism](https://github.com/GerdHirsch/Cpp-TemplateBasics/blob/master/DynamicVSStaticPolymophism/Diagrams/Dynamic.png)

see the [C++ Implementation of the Example](https://github.com/GerdHirsch/Cpp-TemplateBasics/blob/master/DynamicVSStaticPolymophism/src/DynamicPolymorphism.hpp)   
and the [usage](https://github.com/GerdHirsch/Cpp-TemplateBasics/blob/master/DynamicVSStaticPolymophism/src/DemoDynamicPolymorphism.cpp)   

## Static Polymorphism
Another type is static polymorphism and is based on templates.  
This design can be selected if the environment variant can be selected at compile time.

However, if the variation can be selected at compile-time  
and does not have to be exchanged at run-time,   
static polymorphism with C++ templates can be used.   
The component is defined as a template   
and the abstractions are represented as template parameters.   
With this technique, no virtual function table is needed   
and the messages to the abstractions can be inlined, which is the advantage.

The disadvantage is that the variant cannot be exchanged at runtime.   

![Static Polymorphism](https://github.com/GerdHirsch/Cpp-TemplateBasics/blob/master/DynamicVSStaticPolymophism/Diagrams/Static.png)

see the [C++ Implementation of the Example](https://github.com/GerdHirsch/Cpp-TemplateBasics/blob/master/DynamicVSStaticPolymophism/src/StaticPolymorphism.hpp)   
and the [usage](https://github.com/GerdHirsch/Cpp-TemplateBasics/blob/master/DynamicVSStaticPolymophism/src/DemoStaticPolymorphism.cpp)   


But what to do  
when the decision has been made for static polymorphism   
and then some use cases occur that make it necessary to exchange the variants at runtime?   
We don't want to throw away the whole design and make everything more or less new, do we?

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
