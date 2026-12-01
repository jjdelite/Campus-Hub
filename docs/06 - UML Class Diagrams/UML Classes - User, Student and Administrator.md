# User, Student and Administrator Classes

There are two persona types - Student and Administrator - which are concrete classes from the abstract User class

```mermaid
classDiagram
    class User {
        <<abstract>>
        userId : int
        name : String
        email : String
        -passwordHash : String
        +getName() String
        +getEmail() String
        +checkPassword(password : String) Boolean
        -hashPassword(password : String) String
    }
    class Student {
        +getCourses() List~Course~
        +getItems() List~Item~
    }
    class Administrator {
        +searchStudents(text : String)
        +deleteStudent(student : Student)
    }
    User <|-- Student
    User <|-- Administrator
```

## Notes:

- This forces us to to store the hashed password which is a Non-Functional requirement
