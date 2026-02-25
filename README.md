683450059-3 ภัทชราพร บุปผาสิงห์


classDiagram
    class User {
        -string firstname
        -string lastname
        -string email
        -string phone
        +RegisterUser(string, string, string, string) void
        +ShowInfo() void
    }
    
    class Student {
        -string studentId
        -string major
        +SetStudentId(string) void
        +SetMajor(string) void
    }
    
    class Lecturer {
        -string lecturerId
        -string major
        -string rank
        +SetLecturerId(string) void
        +SetMajor(string) void
        +SetRank(string) void
    }
    
    class Guest {
        -string workplace
        -string position
        +SetWorkplace(string) void
        +SetPosition(string) void
    }
    
    class ISpeaker {
        <<interface>>
    }
    
    User <|-- Student
    User <|-- Lecturer
    User <|-- Guest
    Lecturer --|> ISpeaker
    Guest --|> ISpeaker
