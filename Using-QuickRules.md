# Using QuickRules

QuickRules are rules that can be used without annotations, to use QuickRules create a new class that extends it:

```java
public class CustomRule extends QuickRule<EditText> {

    @Override
    public String getMessage(Context context) {
        return "Error Message here";
    }

    @Override
    public boolean isValid(EditText field) {
        // validation logic here
        return false;
    }
}
```

The, you have to associate the `View` to be validate with your `QuickRule`, you do that by adding the link in your `Validator`:

```java
validator.put(viewToValidade, new CustomRule());
```