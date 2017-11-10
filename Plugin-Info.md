## Proposal
One of the main things a reverse engineer will do when starting to analyze a program is examining each function in the program and changing the auto-generated function name to something more descriptive. Depending on the number of functions in a program this can be quite time consuming. It is, however, extremely helpful for clarity when one is spending hours analyzing a program. It also makes multiple calls to the same function easier to identify.

Currently, IDA assigns a name to a function that is the word “sub” followed by a few random numbers. It would be much more helpful if it had some way of analyzing a function and giving it a more unique, useful name. I propose a script or plugin that a reverse engineer can use to automatically examine functions and attempt to provide a more descriptive and unique name. Some heuristics for doing this could include searching for any strings the function uses, other functions they call, or comparisons or math they do, and then combining data from the heuristics into a single function name that can be more useful than the default IDA names.

This will allow a reverse engineer to get started more quickly. They will be able to more quickly and easily identify calls to the same function as a result, and hopefully get a better idea of what each function is before they analyze it. In layman’s terms, I hope to give them a small head start by naming their functions for them.

## Functionality
