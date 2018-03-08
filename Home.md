# Welcome to the RegexLanguage wiki!

At [Clear View Training](www.clearviewtraining.com) we love little languages! The RegexLanguage project is a very simple system comprising a couple of classes, RegexMethod and RegexDispatcher that allows you to create endless languages that work as follows:

1. Detect a regular expression in the source code.

2. Perform an action.

To create a new language:

1. Subclass RegexDispatcher 

2. In your new subclasses create a _sequence of methods_ where each method is annotated with a regular expression. The order in which the methods appear in the class is important!

When your RegexDispatcher class encounters one of the regular expressions in a string passed to it, it executes the corresponding method. You can see a simple example of how it works in the __main__ of the RegexDispatcher.py file or you can take a look at the complete RPN Calculator example in RPNCalculator.py and RPNCalculatorUI.py.