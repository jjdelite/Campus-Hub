# Course

This is Course that could have things like tests and assignments.

```mermaid
classDiagram
    class Course {
        -courseId : int
        -name : String
        -isActivity : Boolean = false
        -owner : Student
        +getName() String
        +rename(name : String, code : String)
        +deleteCourse() int
    }
```

## Notes

- This is called Course but probably needs a better name since it covers activities too
- deleteCourse will delete the Course and all the items like tests and assignments associated with it.
