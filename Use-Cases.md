## Definition

A description of a set of sequences of actions, including variants, that a system performs to yield an observable result of value to an actor.

## Our use cases (textual form)

### UC01 Generate exam

Software System: EasyExam

Actor: Teacher

Preconditions: Teacher is logged in.

MSS:
1. Teacher chooses to generate exam.
2. EasyExam requests for details of the exam.
3. Teacher enters the requested details.
4. EasyExam requests contribution from the Teacher.
5. Teacher <u>contributes (UC02)</u>.
6. EasyExam gives three questions.
7. EasyExam asks for validation.
8. Teacher <u>validates the questions (UC04)</u>.
9. EasyExam generates the exam.

Use case ends

***

### UC02 Contribute

Software System: EasyExam

Actor: Teacher 

Preconditions: Teacher is logged in.

MSS:
1. Teacher accepts to contribute.
2. EasyExam gives X ways to contribute.
3. Teacher selects one.
4. EasyExam opens contribution form depending on the selected option.
5. Teacher fills contribution form.
6. Teacher sends contribution form.
7. EasyExam accepts contribution.

Use case ends 

***

### UC03 Register an educational institute

Software System: EasyExam

Actor: Administrator 

Preconditions: Administrator is logged in.

MSS:
1. Administrator chooses to register an educational institute.
2. EasyExam requests for details of the educational institute.
3. Administrator enters the requested details.
4. EasyExam registers educational institute.

Use case ends 

***

### UC04 Validate questions

Software System: EasyExam

Actors: Teacher, Student 

Preconditions: Teacher/Student is logged in.

MSS:
1. Teacher/Student rates the questions.
2. Teacher/Student comments on the questions.
3. EasyExam accepts Teacher/Student feedback. 

Use case ends 

***

### UC05 Practice exam

Software System: EasyExam

Actors: Student

Preconditions: Student is logged in.

MSS:
1. Student chooses to generate exam.
2. EasyExam requests the topic of the exam.
3. EasyExam requests the difficulty of the exam.
4. Student is given a question.
5. Student solves the question.
6. EasyExam <u>requests a feedback of the question (UC04)</u>.

Use case ends