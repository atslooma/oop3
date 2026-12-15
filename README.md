# OOP Practice in C# (Assignment 3)

Object-Oriented Programming exercises in C#, organized as three small systems.

---

## Exercises

| Module | What it covers |
|---|---|
| **Library** | `Book` with title, author and status; `LibraryManager` with an indexer to find books by title, change status and filter by status |
| **Smart Home** | `ISmartDevice` interface implemented by devices (Light, Fan, …) with turn on / off and status |
| **Tasks** | `UserTask` with priority; `TaskList` to add tasks, mark them complete and filter by priority using an indexer |

## Concepts Practiced

- Classes, properties and constructors
- Interfaces and polymorphism
- Enums
- Indexers
- Collections and LINQ

## Project Structure

```
oop3/
├── library/       # Book, LibraryManager
├── smart home/    # DeviceType, ISmartDevice + devices
├── Ticket/        # UserTask, TaskList
└── Program.cs
```

## Getting Started

**Requirements:** .NET 8 SDK

```bash
git clone https://github.com/atslooma/oop3.git
cd oop3/oop3
dotnet run
```

---

<div dir="rtl">

## نبذة بالعربي

تمارين على البرمجة الكائنية (OOP) بلغة C#، مقسمة إلى ثلاثة أنظمة صغيرة: مكتبة كتب، وبيت ذكي، وقائمة مهام.
تطبق مفاهيم الكلاسات، والواجهات (Interfaces)، والتعدادات (Enums)، والـ Indexers، والمجموعات.

</div>
