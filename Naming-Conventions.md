File names, whether banks, variables, or lists, should be as descriptive as possible.

## Naming Banks
By default the program inserts the Bank's title as the file name when saving.  That, of course, is user modifiable, but keep the bank name descriptive is helpful.

## Naming Variables
When naming Variable files the QBC convention is to include enough description in the file name to indicate what the Variable does.  (Note that this isn't demanded by the program.  The user can do what he/she pleases, but following this convention should improve the user experience.)  For instance a variable that generates integer values between -9 and 9 would be named `int.-9..9.vrbl`.  That file name tells the user what the variable does, making it easier to choose variables for insertion.  The variable type followed by a period should precede the variable range/description.  A string variable should begin with `str.` followed by a description.  Examples:   `str.firstnames.vrbl`, `float.11.0..99.9.vrbl`, `char.A..Z.vrbl`, `int.-1000000..1000000.vrbl`, `int.-1M..1M.vrbl`.  (Note that the last two examples would be equivalent & alternate names for the same variable that covered the integers between a negative 1,000,000 and a positive 1,000,000.)

Inserting the full file name string into a question, however, would likely generate confusion.  In the question it would be better to display a user-generated name, maybe `coeff1`, rather than the file name.  For instance, a simple Algebra equation such as `5x + 2 = 34` might look like this:
```
**coeff1**x + **const1** = **const2**
```
where `coeff1`, `const1`, and `const2` are variables.  The respective variable files might be named `int.-9..9.vrbl`, `int.2..9.vrbl`, and `int.25..50.vrbl` respectively.

## Naming Lists
The convention is to precede the file name with the type of data being listed.  For instance, a list containing the first names of all the individuals in a homeschool family might be named `str.ourfirstnames.lst`.  A list of specific characters might look like this:
```
{m, i, s, p} 
```
and be named `char.mississippi.lst`









