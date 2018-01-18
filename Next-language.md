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