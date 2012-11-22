Android Saripaar is a simple rule-based validation library for Android. The library began with the following design goals:

 - To create a powerful and easy to use library.
 - Eliminate boiler-plate code.
 - Isolate validation logic.
 - Make asynchronous validations seamless.

And these goals have come to fruition with Saripaar.

### Basics ###
 - Saripaar is a rule-based library, so every validation logic goes inside its [Rule](https://github.com/ragunathjawahar/android-saripaar/blob/master/src/com/mobsandgeeks/saripaar/Rule.java).
 - Rules are validated in the order they are added, starting with annotations.
 - Validation results are delivered via callbacks in the [Validator.ValidationListener](https://github.com/ragunathjawahar/android-saripaar/blob/master/src/com/mobsandgeeks/saripaar/Validator.java) interface.
