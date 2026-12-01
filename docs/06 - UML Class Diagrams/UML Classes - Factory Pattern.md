# Factory Pattern

The abstract ItemCreator class and the  and the concreate creator classes that inherit from it. This is the Factory Method part of the design.

```mermaid
classDiagram
    class ItemCreator {
        <<abstract>>
        +type : String
        +icon : String
        +color : String
        +make_item() Item
    }
    class AssignmentCreator {
        +make_item() Item
    }
    class TestCreator {
        +make_item() Item
    }
    class MeetingCreator {
        +make_item() Item
    }
    class JobShiftCreator {
        +make_item() Item
    }
    ItemCreator <|-- AssignmentCreator
    ItemCreator <|-- TestCreator
    ItemCreator <|-- MeetingCreator
    ItemCreator <|-- JobShiftCreator
```

## Notes:

- make_item is implemented in each concrete class depending on the type of item. This keeps the logic for each item separate.
