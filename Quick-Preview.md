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

