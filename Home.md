Welcome to the W15-lab04 wiki!

# Sample Rubric as Github Flavored Markdown Table

Here's the raw stuff to copy/paste:

```
* + o - are indications from Moderator's review
 * o is **ok**, met expectations (no deductions),
 * - **below expectations** (deduction might be made by TA or instructor), 
 * + means **exceeds expectations** 
  * In rare cases, instructor or TA might award points to offset other deductions. No guarantee of this.
 * ? is a flag used by moderators to raise a **question** for the TA to investigate further
* Poss: Possible Points
* Pts: Points Awarded (only filled in by TA or Instructor, NOT by moderator)

[edit] Your own Snowman code

SN (40 pts) Modified as indicated so the snowman has a head
[edit] Two New Classes that Draw Objects

The two classes that draw objects are:
(1) one that is similar to House.java or CoffeeCup.java, that extends GeneralPathWrapper and implements Shape.
(2) one that extends the first one you wrote (and also implements Shape).
Points:
C3 (50 pts) One class should inherit from the other.
C4 (40 pts) Each of them should have a constructor that initializes the encapsulated GeneralPath object so that it can be drawn.
C5 (40 pts) The objects drawn should be recognizable as what they claim to be (i.e. a skateboard should look like a skateboard.)
C6 (40 pts) The code for the objects should show good coding style.
By this point in your programming career, you should know about things like using good variable names, indenting properly, factoring out common code into a subroutine, etc.
[edit] General Good Practices

GP (30 pts) Following Instructions
If there is anything that you should have done that was in the instructions but isn't already covered elsewhere in the grading rubric, these points are the ones that are "at risk" for those items.
Late submissions ALWAYS lose all of these points--and are subject to receiving a zero if the TA has already finished grading the assignment before the submission is received. TO ENSURE THAT YOU GET CREDIT, SUBMIT BEFORE THE DEADLINE.

| Item | +o?- | Poss | Pts | Summary | Comments  
|------|-------|------|-----|--------------------------|-----------
| SG1  |       |  20  |     | SimpleGui1 text,color   |
|------|-------|------|-----|--------------------------|-----------
| SN1  |       |  40  |     | Snowman has head  |
|------|-------|------|-----|--------------------------|-----------
| C1   |       |  20   |     | correct package     |
| C2   |       |  20   |     | extend GeneralPathWrapper, implement Shape     |
| C3   |       |  50   |     | one class inherits from other     |
| C4   |       |  40   |     | constructor inits wrapper GP object |
| C5   |       |  40   |     | object looks reasonable   |
| C6   |       |  40   |     | coding style good   |
|------|-------|------|-----|--------------------------|-----------

| M6   |      |  30  |     | TDD in log  | 
| M7   |      |  30  |     | Gen, ontime | 
| **Item** | **+o?-**| **Poss** | **Pts** | **Summary** | **Comments**  
| B0   |       |  30  |     | javadoc   |
| B1   |       |  10  |     | no-arg constructor    |
| B2   |       |  10  |     | 2-arg constructor    |
| B3   |       |  40  |     | getters/setters|
| B4   |       |  10  |     | toString    |
| B5   |       |  10  |     | equals  |
| B6   |       |  5   |     | main | 
| **Item** | **+o?-**| **Poss** | **Pts** | **Summary** | **Comments**  
| T0   |       |  15  |     | javadoc   |
| T1   |       |  10  |     | no-arg constructor    |
| T2   |       |  10  |     | 2-arg constructor    |
| T3   |       |  40  |     | getters/setters|
| T4   |       |  10  |     | toString    |
| T5   |       |  10  |     | equals  |
```

Here's what it looks like when formated:

* + o - are indications from Moderator's review
 * o is **ok**, met expectations (no deductions),
 * - **below expectations** (deduction might be made by TA or instructor), 
 * + means **exceeds expectations** 
  * In rare cases, instructor or TA might award points to offset other deductions. No guarantee of this.
 * ? is a flag used by moderators to raise a **question** for the TA to investigate further
* Poss: Possible Points
* Pts: Points Awarded (only filled in by TA or Instructor, NOT by moderator)


| Item | +o?- | Poss | Pts | Summary | Comments  
|------|-------|------|-----|-------------|-----------
| M1   |       |  5   |     | Forum post  |
| M2   |       |  5   |     | Forking     |
| M3   |       |  5   |     | Subdir      |
| M4   |       |  5   |     | Files appear|
| M5   |       |  5   |     | pull req    |
| M6   |      |  30  |     | TDD in log  | 
| M7   |      |  30  |     | Gen, ontime | 
| **Item** | **+o?-**| **Poss** | **Pts** | **Summary** | **Comments**  
| B0   |       |  30  |     | javadoc   |
| B1   |       |  10  |     | no-arg constructor    |
| B2   |       |  10  |     | 2-arg constructor    |
| B3   |       |  40  |     | getters/setters|
| B4   |       |  10  |     | toString    |
| B5   |       |  10  |     | equals  |
| B6   |       |  5   |     | main | 
| **Item** | **+o?-**| **Poss** | **Pts** | **Summary** | **Comments**  
| T0   |       |  15  |     | javadoc   |
| T1   |       |  10  |     | no-arg constructor    |
| T2   |       |  10  |     | 2-arg constructor    |
| T3   |       |  40  |     | getters/setters|
| T4   |       |  10  |     | toString    |
| T5   |       |  10  |     | equals  |