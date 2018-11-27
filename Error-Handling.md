## ErrorHandler scope
Mule will execute the first OnErrorContinue or OnErrorPropagate scope whose condition evaluates to true; either a valid DataWeave expression (when attribute) or TYPE.  

## OnErrorContinue
* At the end of the scope:
  * The rest of the flow that threw the error is NOT executed
  * The event is passed up to the next level as if the flow had executed successfully.
* HTTP listener returns an error response

## OnErrorPropagate
* At the end of the scope:
  * The rest of the flow that threw the error is NOT executed
  * The error is rethrown at the next level where it can be handled.

## Default Error Handler
1. Put an error handler outside of a flow
2. Add a global configuration (Global Configurations > Configuration)
3. Change the default error handler in the configuration dialog.
