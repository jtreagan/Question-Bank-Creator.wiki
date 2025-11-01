## Naming Variables
When naming Variable files the QBC convention is to include enough description in the file name to indicate what the Variable does.  For instance a variable that generates integer values between -9 and 9 would be named `int-9..9`.  That file name tells the user what the variable does, making it easier to choose variables for insertion.  Inserting that `int-9..9` string into a question, however, might generate confusion.  In the question it would be better to display a user generated name, maybe `coeff1`, rather than the file name.  For instance, a simple Algebra equation -- 5x + 2 = 34 might look like this:
```
**coeff1**x + **const1** = **const2**
```
where `coeff1`, `const1`, and `const2` are variables.  The respective variable files might be named `int-9..9`, `int2..9`, and `int25..50` respectively.