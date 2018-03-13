# Welcome to the RegexLanguage wiki!

At [Clear View Training](www.clearviewtraining.com) we love little languages! The RegexLanguage project is a very simple system comprising a couple of classes, RegexMethod and RegexDispatcher that allows you to create endless little languages that work as follows:

1. Detect a regular expression in the source code.

2. Perform an action by calling a method.

To create a new language:

1. Subclass RegexDispatcher 

2. In your new subclasses create a _sequence of methods_ where each method is annotated with a regular expression. 

Note: the order in which the methods appear in your subclass is important because more specific regular expressions must always occur before more general ones so they match first.

The RegexDispatcher uses Python 3 function annotations to associate a regular expression with a function as function metadata. This is much cleaner than having a big if statement in your code. Your RegexDispatcher subclass accepts a string, matches it against one of the regular expressions, then automatically calls the associated method. It does this by introspecting to find the method whose regular expression metadata matches the string. Simple! 

You can see a minimal example of how to use RegexDispatcher subclasses in the __main__ of the RegexDispatcher.py file or you can take a look at the complete RPN Calculator example in RPNCalculator.py and RPNCalculatorUI.py. 

The RPN calculator implements a very useable reverse Polish notation calculator and provides a useful example of how you can implement simple stack-based languages in a RegexDispatcher subclass. The calculator has window has three panes which are (from left to right):

1. Input pane.

2. Stack pane.

3. Variable pane.

Enter the calculation in the input pane. For example:

2 5 *

The stack pane shows the stack, and when you have entered the last command, this is where the answer will be. In this case, you will see:

[10.0]

The calculator has variables and these appear in the right-most variable pane. For example, in the input pane enter:

3 4 * x =

This puts "x is 12" in the variable pane and leaves nothing on the stack as the result of the calculation is assigned to the variable.

Have fun!