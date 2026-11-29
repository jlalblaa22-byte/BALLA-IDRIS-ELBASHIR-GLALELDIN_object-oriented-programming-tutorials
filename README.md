# Object-Oriented Programming Fundamentals in Java

**City University Malaysia · Assignment 1 (Individual)**  
**Student:** BALLA IDRIS ELBASHIR GLALELDIN  
**Student ID:** 202507010140  
**Course:** BIT1123 Object-Oriented Programming · Semester 202609  
**Programme:** Bachelor of Information Technology (Honours)  
**Class section:** [Enter your section as shown in MyCAP]

This repository contains seven Java tutorials. The exercises start with console
programs and progress through classes, inheritance, encapsulation, abstraction,
file handling, and a Swing quiz.

## Tutorial folders and entry points

- [Tutorial 1, Week 1](tutorial_1/week_1) — `HelloWorld` and `StudentGrade`
  demonstrate console output, input, and grade selection. The public worksheet
  names the files but does not specify grade cutoffs. This solution uses
  A ≥ 80, B ≥ 70, C ≥ 60, D ≥ 50, and F below 50.
- [Tutorial 1, Week 2](tutorial_1/week_2) — `Main` creates a `Student`,
  prints name, age, and GPA, and calls `study()` and `takeExam()`.
- [Tutorial 2, Weeks 3–4](tutorial_2/week_3-4) — `Main` runs three
  introductions to demonstrate inheritance and runtime polymorphism.
- [Tutorial 3, Week 5](tutorial_3/week_5) — `Main` shows private student
  fields, getters, setters, CGPA validation, and programme. The written answers
  are in [documentation.txt](tutorial_3/week_5/documentation.txt).
- [Tutorial 4, Week 6](tutorial_4/week_6) — `Main` uses the employee
  superclass and adds lecturer subject and department.
- [Tutorial 5, Week 7](tutorial_5/week_7) — `Main` operates a washing
  machine, refrigerator, air conditioner, and microwave through `Appliance`.
- [Tutorial 6, Weeks 8–9](tutorial_6/week_8-9) — `Main` reads three to-do
  items into an ArrayList, saves them to `task.txt`, and reloads the file.
  `Main --list-only` runs Activity 1 without writing a file.
- [Tutorial 7, Week 10](tutorial_7/week_10) — `QuizBattleGUI` opens a
  three-question Swing quiz with two choices, feedback, and scoring.

The assignment’s compressed tutorial numbering determines the top-level
folders. Each weekly sheet has its own subfolder so the files called
`Main.java` and `Student.java` can be compiled independently.

## Technologies and running the tutorials

Use a Java Development Kit (JDK 11 or later), a terminal, and a Java editor such
as VS Code. Run commands from the repository root and compile one week at a time.

```text
cd tutorial_1/week_1
javac *.java
java HelloWorld
java StudentGrade
```

For Weeks 2–9, start in the folder for the week and run `javac *.java` followed
by `java Main`. For Weeks 8–9, run from that weekly folder so the program uses
the expected `task.txt` location. To try the list-only exercise, run
`java Main --list-only`.

For Week 10, open a terminal on a computer with a desktop. GitHub Codespaces
can compile the program, and a local desktop can display the Swing window.

```text
cd tutorial_7/week_10
javac *.java
java QuizBattleGUI
```

## Reflection summary

The exercises show how classes group data with behaviour. Comparing the
`Student` examples illustrates how access control prevents invalid edits.
The `Person` and `Appliance` examples show how one method call can produce
different behaviour depending on the object's type. The file and GUI exercises
add two new responsibilities: keeping data across runs and responding to events.

Use [myreport.pdf](myreport.pdf) as a reflection draft. Add your own examples,
verification and revisions, complete your details, and insert your repository
URL before submission. Attach the assignment's AI declaration after completing
your review.
