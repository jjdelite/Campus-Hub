# Item

A Campus Hub planner item: an assignment, test or quiz, project, meeting, job shift etc.

```mermaid
classDiagram
    class Item {
        -itemId : int
        -title : String
        -type : ItemType
        -dueDate : Date
        -dueTime : Time
        -location : String = ""
        -notes : String = ""
        -completed : Boolean
        -owner : Student
        -course : Course
        +update(changes : Map) void
        +markComplete() void
        +delete() void
    }
```

## Notes:

- It can be associated with a course / activity ... or not
- these attributes and methods handle different types of items like assignments and meetings
