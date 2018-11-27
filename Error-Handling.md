## ErrorHandler scope
Mule will execute the first OnErrorContinue or OnErrorPropagate scope whose condition evaluates to true; either a valid DataWeave expression (when attribute) or TYPE.  

If a flow has a defined ErrorHandler scope then the first OnErrorContinue or OnErrorPropagate whose conditions (when attribute) or type evaluates to true. If no OnErrorContinue or OnErrorPropagate scopes evaluate to true then the DEFAULT MULE ERROR HANDLER will be used. NOT the global application error handler (if defined). If a flow does not have a defined ErrorHandler then the global application error handler will be used and only then the default mule error handler.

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
