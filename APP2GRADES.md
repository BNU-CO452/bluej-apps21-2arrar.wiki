# App21-02: Grades
## Description
This application is modelled on the real situation of completing a BSc (Hons) Degree at Bucks New University, if 
you are unfamiliar with that please read [The BSc Awards wiki page](https://github.com/BNU-CO452/BlueJ-Apps/wiki/BSc-Awards).

The applications is used to calculate the final mark and grade for a student who has completed four modules as part of their course.  To complete a module the students must be awarded a mark of 40% or more.

In this first version of the App you can assume that there will only ever be four modules in a course, and no final grade can calculated unless the student has completed four modules (passed with a mark of 40% or more).  

You can use an ArrayList to store 4 modules, or you can simply have four attributes in a Course, one for each of the modules.

## Basic Requirements
The application must have the following features
1. It can create a Student object.
2. It can create a Course object.
3. A student can be enrolled on a course.
4. It can create a Module with a title, a module code and credit.
5. Module details can be printed.
5. A course must consist of four modules.
7. Four modules can be added to a course.
8. The student's course and four modules can be printed

## Main Requirements

1. A percentage mark (0-100) can be awarded to a student for each module
2. The course and its four modules and the marks can be printed.
3. A grade can be calculated and printed for each mark
4. An average grade can be calculated for a student having completed 4 modules in a course.
5. Print a student transcript of the course grade and the marks/grades for the four modules.

Marks are always whole numbers and they can be converted into grades using the following conversion table:-

* Mark  0        = NS (Not submitted)
* Marks 1 - 39   = F
* Marks 40 - 49  = D
* Marks 50 - 59  = C
* Marks 60 - 69  = B
* Marks 70 - 100 = A

## Advanced Requirements
1. Add a list of students to the course class.
![Advanced Step 1](https://github.com/BNU-CO452/bluej-apps21-2arrar/blob/master/app212-grades/tests/AdvancedStage1.PNG)
[Advanced Step 1 Terminal](https://github.com/BNU-CO452/bluej-apps21-2arrar/blob/master/app212-grades/tests/AdvancedStage1.txt)

2. Print out an enrolment list for a course.
I attempted to try and code an action that would help print all the Students enrolled in the course, however I was unable to do so. Here is the attempted code used to try create the action. Due to this, Step 2 is not complete.
[Advanced Step 2 ATTEMPTED](https://github.com/BNU-CO452/bluej-apps21-2arrar/blob/master/app212-grades/tests/Advanced%20Stage%20Fail.txt)

## Design
*To be replaced by the student*

![Class Diagram](https://github.com/BNU-CO452-Derek/BlueJ-Apps21/blob/main/app213-grades/tests/app213-03.jpg)

## Testing Stage 1

The following tests should be carried out first without any coding:-

1. Create and print a student with your name
2. Create a course with your course details
3. Enrol the student on the course
4. Print the student's course
4. Create a module (co452 Programming Concepts)
5. Add the module to the course.
6. Create a ModuleMark
7. Set a value for the ModuleMark
8. Add a ModuleMark to a student
9. Print out the Transcript.

![Stage 1 Proof](https://github.com/BNU-CO452/bluej-apps21-2arrar/blob/master/app212-grades/tests/EVID-APP2-STAGE1.PNG)

## Testing Stage 2
You will see that the Student class cannot print out grades, module details or marks.  

Code needs to be added to:-

1. Add four modules to a course.
2. Print out the course with four modules
3. Award test marks for all four modules in the Student class
4. Print out the Student Transcript with four module marks
5. Convert a mark into a grade (in the course class)
6. Print out the Student Transcript with four grades.
7. Calculate an average mark and grade for the Student's course.
8. Print out the average mark and grade in the Student transcript.

![Stage 2 Proof](https://github.com/BNU-CO452/bluej-apps21-2arrar/blob/master/app212-grades/tests/Stage2Proof2.PNG)

The tests can be completed using the BlueJ object-bench and some test code.  The results recorded in the terminal window and saved as a text file.
The text file should be stored in the repository, and a link to that file added here.

<em>To be added by the student</em>

[Link to the Terminal Window Tests Stage 1](https://github.com/BNU-CO452/bluej-apps21-2arrar/blob/master/proof/APP2TERM1.txt)
     
[Link to the Terminal Window Tests Stage 2](https://github.com/BNU-CO452/bluej-apps21-2arrar/blob/master/app212-grades/tests/Stage2Proof2.txt)

## Additional Tests

Test to see if a grade is given when a module is not passed.

![Additional Test 1](https://github.com/BNU-CO452/bluej-apps21-2arrar/blob/master/app212-grades/tests/Stage2BelowMarksProof.PNG)
[Additional Test 1 Terminal](https://github.com/BNU-CO452/bluej-apps21-2arrar/blob/master/app212-grades/tests/Stage2BelowMarksProof.txt)


What happens if a mark of 200 is entered/ What happens if a 5th module is added to a course.

![Additional Test 2](https://github.com/BNU-CO452/bluej-apps21-2arrar/blob/master/app212-grades/tests/Stage2AboveMarkNewCourse.PNG)
[Additional Test 2 Terminal](https://github.com/BNU-CO452/bluej-apps21-2arrar/blob/master/app212-grades/tests/Stage2AboveMarksNewCourse.txt)

## Real Marking System
![BNU-CMS](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/bnu-cms.jpg)

## Evaluation
A list of 5 possible limitations of its functionality or improvements that could be made to this application to make it more useful

<em>To be Added by the student</em>

1. Unfortunately there is no user interface, meaning the program can only be used within the BlueJ Software
2. No continuous information such as year/attendance/work hand-ins is recorded
3. A feature of this program is that it successfully displays applied information in its correct formats
4. An improvement of this program would be to improve detail layout
5. Another improvement would be to be able to add multiple courses and have them displayed when prompted