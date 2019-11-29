## Introduction

The platform is focused on universities and institutes that look to access and share material with other educational institutions. Initially, this platform will be focused on STEM subjects. There are two categories of users: Teachers and Students. 

### Teacher

Licensed higher level teachers that are looking for reliable problems and exercises. *EasyExam* should allow these teachers to explore, store and manage problems and exercises, as well as help them to generate exams and problem sets.

### Student

Students that are looking for better ways to study and practice a certain subject. *EasyExam* will allow these students to generate problem sets and explore problems and exercises so that they can study.

## Features

- User management
- Exam generation
- Dashboard (Exam organization) 
- Feedback and crowdsourcing
- Administration of an educational institute

**Links:**
- [Feature Release Plan](https://github.com/utec-cs2901-2019-2/easy-exam-grupo-iii/projects/2)
- [User stories categorized by Feature](https://github.com/utec-cs2901-2019-2/easy-exam-grupo-iii/wiki/Features)
- [Milestones](https://github.com/utec-cs2901-2019-2/easy-exam-grupo-iii/milestones)

## Architecture Design

### Class Diagram

![](https://github.com/utec-cs2901-2019-2/easy-exam-grupo-iii/blob/master/docs/diagrams/easy-exam-class-diagram(1).png)

### Architecture Diagram

![](https://github.com/utec-cs2901-2019-2/easy-exam-grupo-iii/blob/master/docs/diagrams/architecture-diagram.png)

### Components Diagrams

#### Controllers

![](https://github.com/utec-cs2901-2019-2/easy-exam-grupo-iii/blob/master/docs/diagrams/api-gateway-class-diagram(1).png)

#### Auth

![](https://github.com/utec-cs2901-2019-2/easy-exam-grupo-iii/blob/master/docs/diagrams/auth-class-diagram.png)

#### Exam Generator

![](https://github.com/utec-cs2901-2019-2/easy-exam-grupo-iii/blob/master/docs/diagrams/exam-generator-class-diagram(1).png)

#### Question Manager

![](https://github.com/utec-cs2901-2019-2/easy-exam-grupo-iii/blob/master/docs/diagrams/question-manager-class-diagram.png)

### Interactions between components

![](https://github.com/utec-cs2901-2019-2/easy-exam-grupo-iii/blob/master/docs/diagrams/login-process.png)

![](https://github.com/utec-cs2901-2019-2/easy-exam-grupo-iii/blob/master/docs/diagrams/generate-exam-process.png)

![](https://github.com/utec-cs2901-2019-2/easy-exam-grupo-iii/blob/master/docs/diagrams/rate-process.png)
