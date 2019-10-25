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

![](https://github.com/utec-cs2901-2019-2/easy-exam-grupo-iii/blob/dev/docs/diagrams/easy-exam-class-diagram.png)

### Architecture Diagram

![](https://github.com/utec-cs2901-2019-2/easy-exam-grupo-iii/blob/dev/docs/diagrams/architecture-diagram.png)

### Components Diagrams

#### API Gateway

![](https://github.com/utec-cs2901-2019-2/easy-exam-grupo-iii/blob/dev/docs/diagrams/api-gateway-class-diagram.png)

#### Auth

![](https://github.com/utec-cs2901-2019-2/easy-exam-grupo-iii/blob/dev/docs/diagrams/auth-class-diagram.png)

#### Exam Generator

![](https://github.com/utec-cs2901-2019-2/easy-exam-grupo-iii/blob/dev/docs/diagrams/exam-generator-class-diagram.png)

#### Question Manager

![](https://github.com/utec-cs2901-2019-2/easy-exam-grupo-iii/blob/dev/docs/diagrams/question-manager-class-diagram.png)

#### UI 

![](https://github.com/utec-cs2901-2019-2/easy-exam-grupo-iii/blob/dev/docs/diagrams/ui_class_diagram.png)

### Interactions between components

![](https://github.com/utec-cs2901-2019-2/easy-exam-grupo-iii/blob/dev/docs/diagrams/login-process.png)

![](https://github.com/utec-cs2901-2019-2/easy-exam-grupo-iii/blob/dev/docs/diagrams/generate-exam-process.png)

![](https://github.com/utec-cs2901-2019-2/easy-exam-grupo-iii/blob/dev/docs/diagrams/rate-process.png)
