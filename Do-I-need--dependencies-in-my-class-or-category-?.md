You need to implement `+dependencies` if:

1. Your class uses `+load` and messages other classes or any categories.
2. Your category uses `+load` and messages other classes or any categories.
3. Your category is overriding a method a global variable or something else shared with others.

> You can get by without `+dependencies`, if the category is overriding a method of its class only and you can somehow ensure, that no other category will attempt the same.
