# Command Pattern

Command class is abstract and the concrete commands that inherit from it.

Everything the user does is one of these concrete commands.

```mermaid
classDiagram
    class Command {
        <<abstract>>
        +name : String
        +student : Student
        +execute() Boolean
        +undo() Boolean
    }
    class AddItemCommand {
        +execute() Boolean
        +undo() Boolean
    }
    class EditItemCommand {
        +execute() Boolean
        +undo() Boolean
    }
    class MarkCompleteCommand {
        +execute() Boolean
        +undo() Boolean
    }
    class DeleteSelectedCommand {
        +execute() Boolean
        +undo() Boolean
    }

    Command <|-- AddItemCommand
    Command <|-- EditItemCommand
    Command <|-- MarkCompleteCommand
    Command <|-- DeleteSelectedCommand

```

## Notes:

- All the commands have an execute method that say how each action does the command
