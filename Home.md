# Question Bank Creator

Welcome to the Question Bank Creator (QBC) wiki!

This program is targeted at teachers, homeschool parents, and curriculum developers.  It is especially useful for teaching math and science, although it also can be used to aide the teaching of other disciplines. QBC allows the construction of test/worksheet/quiz/individual practice questions that contain dynamic content. It then saves those questions in user-defined ‘question banks’, thus keeping related questions together in the same file. Using QBC a parent or teacher can create variables that generate dynamic values (either numeric, character, or string) using random or pseudo-random criteria set by the user.  Once created those variables can then be inserted into the text of the question. After the variable have been added and the question is complete, it is stored in a file (a _**'question bank'**_) for later access as needed. Teachers can also make the app/questions available to students for student-directed practice.

## A more detailed description and example

Suppose you want to teach your student how to solve a simple distance-rate-time problem and the text of the problem looks something like this:

    **Coach Roberts told Jimmy that he ran the 10 km race at last Saturday’s track meet in 70 minutes. What was his average speed?**

In the above problem the numbers ‘10’ and ‘70’ would each be replaced by a dynamic variable that randomly generates values from within teacher-proscribed boundaries. For instance the “distance” variable might allow for integer values between 8 and 15 with the teacher setting those boundaries (presumably so that the problem remains plausible). The “time” variable might run from 60 to 120 in one decimal place increments, again with the teacher setting the variable’s limits. When the problem is outputted for use in a worksheet or quiz, the variables are recalculated. For instance, the recalculated problem might look like:

### Coach Roberts told Jimmy that he ran the 12 km race at last Saturday’s track meet in 90.3 minutes. What was his average speed?

To make the problem more interesting, the teacher might have the two personal names in the problem be randomly chosen from lists. Maybe the lists might look like this:

    **Coaches: {Roberts, Jones, Gupta, Baldwin, Gaskill}**
    **StudentNames: {Jimmy, Andrea, Bob, Julia, Harry, Clem, Mabel}**

Then the names in the problem could be replaced by variables that randomly choose values from those respective lists. Now, a recalculated problem could look like this:

**    Coach Baldwin told Clem that he ran the 11 km race at last Saturday’s track meet in 85.7 minutes. What was his average speed?**

Thus the problem and the skills required to solve it remain essentially the same with the numbers (and answers) being different. This allows the student to practice until he/she feels confident in his/her abilities. Of course, in a classroom situation, the teacher can also use this feature to print multiple versions of a test or quiz to prevent cheating.