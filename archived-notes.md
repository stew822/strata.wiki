# Home page
This wiki serves as the design document for `strata`.

See the [[Quick Preview]], read the [[Rationale]] then see the [[Overview]].

This project is really a kind of middleware, existing between the description of an application, and its implementation.
https://en.wikipedia.org/wiki/Middleware
https://en.wikipedia.org/wiki/Message-oriented_middleware

The specification should allow access to the hundreds of libraries already developed
https://en.wikipedia.org/wiki/Library_Oriented_Architecture

It should be modular
https://en.wikipedia.org/wiki/Modular_programming

I think it will have to be event-based, being descriptive
https://en.wikipedia.org/wiki/Event-driven_programming

It's almost a type of metaprogramming I think
https://en.wikipedia.org/wiki/Metaprogramming

Also can learn from other languages with compile into multiple platforms and languages:
* https://en.wikipedia.org/wiki/Haxe
* https://en.wikipedia.org/wiki/Neko_(programming_language)
* https://en.wikipedia.org/wiki/Monkey_X
* https://en.wikipedia.org/wiki/Vala_(programming_language)
* http://cordova.apache.org/docs/en/latest/

Will it be https://en.wikipedia.org/wiki/Homoiconicity ?
I think it might

Web apps and desktop apps will meet in the middle
http://2ality.blogspot.com/2008/04/online-eclipse-e4-lack-of-imagination.html


I should review the cross-platform toolkits already available:
https://en.wikipedia.org/wiki/Cross-platform



## Reading about similar projects
* !!! https://en.wikipedia.org/wiki/XL_(programming_language)
* !!! I guess the project is a https://en.wikipedia.org/wiki/Transformation_language
* ! https://en.wikipedia.org/wiki/XML_transformation_language
* !!! [[https://en.wikipedia.org/wiki/QML]]
* !!! [[https://github.com/unktomi/form-follows-function/]]
* [[https://en.wikipedia.org/wiki/JavaFX_Script]]
* [[https://en.wikipedia.org/wiki/Curl_(programming_language)]]
* http://wiki.c2.com/?CurlLanguage
* "Like Visual Basic, Curl uses an event-driven execution model." [[http://www.curl.com/products/prod/language/]]
* Event-driven network software framework  https://en.wikipedia.org/wiki/Twisted_(software)
* Interesting attempt to embed descriptive commands into a web page https://en.wikipedia.org/wiki/ColdFusion_Markup_Language 


## Relevent theories and readings
* !!! [[https://en.wikipedia.org/wiki/Reactive_programming]]
* !!! https://en.wikipedia.org/wiki/Automatic_programming
* !!! https://en.wikipedia.org/wiki/Intentional_programming
* !!! should incorporate principles of https://en.wikipedia.org/wiki/Extensible_programming
* ! https://en.wikipedia.org/wiki/Language-oriented_programming (because we will use interfaces, which are basically small DSLs, to actually do work)
* 

I really don't understand this, but it seems to have relevent ideas.
* https://en.wikipedia.org/wiki/Web_Ontology_Language
* https://en.wikipedia.org/wiki/Resource_Description_Framework
* https://en.wikipedia.org/wiki/RDF_Schema
* https://en.wikipedia.org/wiki/Semantics_(computer_science)

* https://en.wikipedia.org/wiki/Ontology_language

* https://en.wikipedia.org/wiki/Resource-oriented_computing
* https://en.wikipedia.org/wiki/Semantic-oriented_programming
* https://en.wikipedia.org/wiki/Concept_programming
* https://en.wikipedia.org/wiki/Single_source_of_truth
* 


## Describing method signatures, or expectations
* https://en.wikipedia.org/wiki/Web_Services_Description_Language
* https://en.wikipedia.org/wiki/Type_signature#Method_signature





## Other types of interesting software
* HTML Markup and templating that don't require you to edit HTML [[http://docs.diazo.org/en/latest/introduction.html]]
* 

## Organising content
* [[https://en.wikipedia.org/wiki/Open_Semantic_Framework]]












# Declarative programming for applications

I have been thinking about how we can apply declarative programming to improve the process of developing applications.

Declarative programming is [defined on Wikipedia](https://en.wikipedia.org/wiki/Declarative_programming) as anything that isn't imperative programming. Common examples include database query languages like SQL or constraint-solving languages which present multiple solutions to a set of constraints. The point is that the programmer __describes__ what he wants, rather than listing the steps taken to achieve the result.

I think if this idea were applied to applications, it could make development much easier.

For a simple example, we may want to program a calculator application. It has to ask for some numbers and the operations to be performed on them, then display the result.

It could be written in imperative style quite simply if a terminal was used as the user interface, eg.
```
function main()
{
	print( "Enter first number: ";
    first_number = input();
    print( "Enter second number: ");
    second_number = input();
    print( "Enter operation: ");
    operation = input();
    if( operation == "+")
    	print( first_number + second_number )
    else
    	print( "unknown operation" )
}
```

And that's a simple and functional calculator.

It could also be described in simple English terms by the following:
```
ASK FOR first_number, second_number, operation
WHEN (first_number, second_number, operation) IS ANSWERED
	PRINT first_number + second_number
```

This declarative style describes what the program does. The first, imperative style, describes how the program is implemented. Notably, the declarative style does not specify that a terminal is used as the user interface. This program description could equally describe an interaction in a terminal, a desktop application, a mobile app or a web application. The __mode of implementation__ could be specified during the compilation step, depending on what platform is targeted.

However, this is a very simple example. In the case of real applications, there is a need to provide for style hinting to ensure the user interface is usable.

I think it should be possible to develop a specification for applications, in the same way that HTML and CSS is a specification for how text is presented in web pages. I think that this would be a very interesting area of research. If a specification was developed, then compilers could take the description of the application and compile it for a number of different platforms.

I think that programming is in general is converging towards this end point, and it just hasn't been acknowledged yet.

For example, if you look at all of the libraries and frameworks, they are all converging towards a common object-oriented interface with some slight differences

These frameworks allow you to specify the parameters of your object when it is constructed, and essentially then the object acts like an independent entity

I envision an specification for applications to describe the interface used for a variety of different tasks, eg. an interface for creating a desktop GUI, an interface for terminal I/O, an interface for HTML, etc.

These all are user interfaces. They could all inherit from a base "user interface" interface. Consequently, if you described your interface in terms of the "UI" interface, it could then be represented in the implementation by the GUI, HTML or Terminal I/O interface.

These interfaces would form the framework for how you specify the behaviour of your application. For example, if you wanted a button, using a library you could create a button with behaviour eg. in JavaScript

```
my_button = new Button();
my_button.onclick = new function() { /* do some code */ };
my_button.text = "Press me"
```

However, in the specification, there could be an interface that describes a button in general:

```
INTERFACE BUTTON
	ACTION onclick
    STRING text
```

Then, in the description of your application, you could use this interface to create a button:

```
my_button = BUTTON(
	onclick = ACTION( /*...*/ )
    text = STRING( "Press me" )
 )
```

This description could then be used to generate a button in any of the GUI frameworks or HTML.

What happens when a user clicks a button could be describe by an ACTION. How does the system respond to actions? Perhaps it could be implemented through receiving messages and updating states. If the application is simply described as a tree of objects, where each branch of the tree has a fixed object type, then the actual object or value could be swapped out - changing the application state - while preserving the type of that node of the tree.

However, is this design immutable? I am not sure.

Anyway, the calculator could then be described in the following way, assuming that we define our interfaces appropriately.

```

calculator = UI_APPLICATION(
	asks = LIST< QUESTION >(
    	first_number = QUESTION( text = "First number?" )
        second_number = QUESTION( text = "Second number?" )
        operation = QUESTION( text = "Operation?" )
    )
    
    # SET inherits from ACTION
    onAnswer = SET(
    	set = calculator.screen.value
        to = calculator.asks.first_number + calculator.asks.second_number
    )
)

```












# Overview
The specification would consist of three main elements.
* `interfaces`, which act like interfaces in programming languages. 
* `descriptions`, which provide the configuration values for the object. These descriptions can fulfil interfaces.
* further, it should have some mechanism for allowing a single `description` to satisfy multiple `interfaces` (see [#1](/stew822/strata/issues/1)).








# Preview

This is an example description of an application that adds two numbers.

```
use ui.print as output
use ui.input as input

calculator = UI_APPLICATION(
    # asks has type QUESTION, but MULTIPLE allows multiple QUESTIONS to be used.
    asks = MULTIPLE< QUESTION >(
    	first_number = QUESTION( text = "First number?" )
        second_number = QUESTION( text = "Second number?" )
    )
    
    # SET inherits from ACTION
    onAnswer = SET(
    	set = output
        to = calculator.asks.first_number + calculator.asks.second_number
    )
)
```









# Rationale

Declarative programming is [defined on Wikipedia](https://en.wikipedia.org/wiki/Declarative_programming) as anything that isn't imperative programming. Common examples include database query languages like SQL or constraint-solving languages which present multiple solutions to a set of constraints. The point is that the programmer __describes__ what he wants, rather than listing the steps taken to achieve the result.

I think if this idea were applied to applications, it could make development much easier.

For a simple example, we may want to program a calculator application. It has to ask for some numbers and the operations to be performed on them, then display the result.

It could be written in imperative style quite simply if a terminal was used as the user interface, eg.
```
function main()
{
	print( "Enter first number: ";
    first_number = input();
    print( "Enter second number: ");
    second_number = input();
    print( "Enter operation: ");
    operation = input();
    if( operation == "+")
    	print( first_number + second_number )
    else
    	print( "unknown operation" )
}
```

And that's a simple and functional calculator.

It could also be described in simple English terms by the following:
```
ASK FOR first_number, second_number, operation
WHEN (first_number, second_number, operation) IS ANSWERED
	PRINT first_number + second_number
```

This declarative style describes what the program does. The first, imperative style, describes how the program is implemented. Notably, the declarative style does not specify that a terminal is used as the user interface. This program description could equally describe an interaction in a terminal, a desktop application, a mobile app or a web application. The __mode of implementation__ could be specified during the compilation step, depending on what platform is targeted.

However, this is a very simple example. In the case of real applications, there is a need to provide for style hinting to ensure the user interface is usable.

I think it should be possible to develop a specification for applications, in the same way that HTML and CSS is a specification for how text is presented in web pages. I think that this would be a very interesting area of research. If a specification was developed, then compilers could take the description of the application and compile it for a number of different platforms.

I think that programming is in general is converging towards this end point, and it just hasn't been acknowledged yet.

For example, if you look at all of the libraries and frameworks, they are all converging towards a common object-oriented interface with some slight differences

These frameworks allow you to specify the parameters of your object when it is constructed, and essentially then the object acts like an independent entity

I envision an specification for applications to describe the interface used for a variety of different tasks, eg. an interface for creating a desktop GUI, an interface for terminal I/O, an interface for HTML, etc.

These all are user interfaces. They could all inherit from a base "user interface" interface. Consequently, if you described your interface in terms of the "UI" interface, it could then be represented in the implementation by the GUI, HTML or Terminal I/O interface.

These interfaces would form the framework for how you specify the behaviour of your application. For example, if you wanted a button, using a library you could create a button with behaviour eg. in JavaScript

```
my_button = new Button();
my_button.onclick = new function() { /* do some code */ };
my_button.text = "Press me"
```

However, in the specification, there could be an interface that describes a button in general:

```
INTERFACE BUTTON
	ACTION onclick
    STRING text
```

Then, in the description of your application, you could use this interface to create a button:

```
my_button = BUTTON(
	onclick = ACTION( /*...*/ )
    text = STRING( "Press me" )
 )
```

This description could then be used to generate a button in any of the GUI frameworks or HTML.

What happens when a user clicks a button could be describe by an ACTION. How does the system respond to actions? Perhaps it could be implemented through receiving messages and updating states. If the application is simply described as a tree of objects, where each branch of the tree has a fixed object type, then the actual object or value could be swapped out - changing the application state - while preserving the type of that node of the tree.

However, is this design immutable? I am not sure.

Anyway, the calculator could then be described in the following way, assuming that we define our interfaces appropriately.

```

calculator = UI_APPLICATION(
	asks = LIST< QUESTION >(
    	first_number = QUESTION( text = "First number?" )
        second_number = QUESTION( text = "Second number?" )
        operation = QUESTION( text = "Operation?" )
    )
    
    # SET inherits from ACTION
    onAnswer = SET(
    	set = calculator.screen.value
        to = calculator.asks.first_number + calculator.asks.second_number
    )
)

```

