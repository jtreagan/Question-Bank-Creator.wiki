## Naming Variables
When naming Variable files the QBC convention is to include enough description in the file name to indicate what the Variable does.  (Note that this isn't demanded by the program.  The user can do what he/she pleases, but following this convention should improve the user experience.)  For instance a variable that generates integer values between -9 and 9 would be named `int.-9..9.vrbl`.  That file name tells the user what the variable does, making it easier to choose variables for insertion.  The variable type should precede the variable range/description.  A string variable should begin with `str.` followed by a description.  Examples:   `str.firstnames.vrbl`, `float.11.0..99.9.vrbl`, `char.A..Z.vrbl`

Inserting the full file name string into a question, however, would likely generate confusion.  In the question it would be better to display a user-generated name, maybe `coeff1`, rather than the file name.  For instance, a simple Algebra equation such as `5x + 2 = 34` might look like this:
```
**coeff1**x + **const1** = **const2**
```
where `coeff1`, `const1`, and `const2` are variables.  The respective variable files might be named `int.-9..9.vrbl`, `int.2..9.vrbl`, and `int.25..50.vrbl` respectively.