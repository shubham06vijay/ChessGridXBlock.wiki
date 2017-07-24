**# ABSTRACT**

The purpose of this document is to present a detailed description of the Grid Component
framework. It will explain the purpose and features of the system, the interfaces of the
system, what the system will do and the constraints under which it must operate. This
document is intended for both the students and the teachers in the system.
This system will create Grid Component Library for Open edX platform. It can used to
create assessments in Open edX which require a grid. It can be used to create
assessments for board games like crossword puzzle, Sudoku, chess etc.
This package provides an XBlock for use with the open edX platform which provides a
library containing functions to create and customize the grid. Teachers can use the
functions to create the grid for assessments and to provide the solution. Students will be
asked to complete the assessment. The answers are auto-checked using the function
provided which compares it with the teacher’s solution.

**# TABLE OF CONTENTS**
* Introduction
1. Current state of online learning
1. o MOOC
1. o Open edX and XBlock
1. o Objective
1. o Purpose
1. o Intended Audience
1. o Course
1. o Assumptions
1. o Success Criteria
* Overall Description
1. o Grid Component
* Chess XBlock
1. o Use Case Diagram
1. o Student View
1. o Studio View
1. o Functional Requirements
1. o Data Description
* External Interface requirements
1. o User Interfaces
1. o Hardware interfaces
1. o Software interfaces
1. o Communication interfaces
* Workflow
1. o Studio View
1. o Student View
1. o Hardware requirements
1. o Software requirements
* Future Work
* References

# **1. INTRODUCTION**
### _1.1 Current state of online learning._
Traditional classroom training method is no longer viable as it requires large budgets, extensive
planning and logistics. The corporate world is growing at a fast pace and the competition is
getting fiercer.
No company wants to lose the edge. More and more companies are focussing on human capital
to increase their productivity. That’s why many are shifting their attention to elearning as a
technological solution to this problem. 98% of companies, nowadays, use online learning to
control the delivery and management of training to its employees.
E-learning makes the individualised tutoring, a reality. It has been studied, as a part of ATI
research that invidualisation of learning reaps much better results as compared to the traditional
classroom system, which follows the theory of ’one size fits all’. E-learning is nowadays, also
finding applications in distance education as well as blended learning.
Using technology in the learning assists in changing the process from one based on rote to one
based on comprehension. Besides this, even for students also, without visiting anywhere, at the
least possible cost possible can get access to high quality education from the best resources ,
people in and around the world

### _1.2 MOOC_
One of the forms of offering E-Learning being MOOC. A MOOC(Massive Open Online Course)
is an online course aimed at unlimited participation and open access via the web. In addition to
traditional course materials such as filmed lectures, readings, and problem sets, many MOOCs
provide interactive user forums to support community interactions among students, professors,
and teaching assistants (TAs).MOOCs use closed licenses for their course materials while maintaining free access for students.
Its most common benefits include improving access to higher education, providing an affordable
alternative to formal education, sustainable Development Goals.

### _1.3 Open edX and XBlock_
The Open edX platform is a free and open source course management system (CMS) that was
originally developed by edX. The Open edX platform is used all over the world to host Massive
Open Online Courses (MOOCs) as well as smaller classes and training modules. Open edX is the
open source platform that powers edX courses.
Through the commitment to the open source vision, edX code is freely available to the
community. Institutions can host their own instances of Open edX and offer their own classes.
Educators can extend the platform to build learning tools that precisely meet their needs. And
developers can contribute new features to the Open edX platform.
To create rich, engaging online courses, course authors must be able to combine components
from a variety of sources.
XBlock, which is edX’s component architecture, makes this possible. Courses are built
hierarchically of pieces called XBlocks. Like HTML division tags, XBlocks can represent pieces
as small as a paragraph of text, a video, or a multiple-choice input field, or as large as a section, a
chapter, or an entire course.
XBlocks are not limited only to delivering courses. A complete educational ecosystem will make
use of a number of web applications, all of which will need access to course content and data.
XBlocks provide the structure and APIs needed to build components for use in all of these
applications.

_### 1.4 OBJECTIVE_
The main objective of this project is to prepare a grid component library for Open edX platform
and test it using Chess Assessment XBlock. The project also accepts robust course content with
weekly lessons and assignments for CHS109 course on the MOOC platform of IIT Bombay.

_### _1.5 PURPOSE__
To enhance the platform of IIT BombayX.

_### _1.6 INTENDED AUDIENCE__
The intended audience are those who have very little or no knowledge of chess. For that reason,
this course starts from very basic introduction of Chess. Mostly kids but people of all age can
enroll in the course to learn Chess, a two-player strategy board game played on a chessboard, a
checkered game board with 64 squares arranged in an 8x8 grid.

### _1.7 COURSE_
A course will be created to teach basics of Chess.
There will be lessons covering strategies involved in chess including introductory lesson which
covers basics of chess.
The teacher can make questions using the grid component library for XBlock.
For Assessment the student will be given a specific configuration of board and will be asked to
make the correct move as per the strategy mentioned in the question.
The student can select the pieces represented on the board using a single click and move it to the
desired location using double click and submit the solution.
The solution is then automatically graded against the solution provided by the teacher.
The student can check his/her grades and progress.