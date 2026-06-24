# Student Class - Python OOP Practice 🚀

This repository contains my Python OOP practice.

## Concepts Covered

* Class and Object
* Constructor (`__init__`)
* Instance Variables
* Methods

## Description

Created a `Student` class to store student details like name, age, and course.

The `display()` method is used to display the student information.

## Example Output

```
Name: Pravallika
Age: 20
Course: CSE
```

## Code

```python
class Student:

    def __init__(self, name, age, course):
        self.name = name
        self.age = age
        self.course = course

    def display(self):
        print("Name:", self.name)
        print("Age:", self.age)
        print("Course:", self.course)


student1 = Student("Pravallika", 20, "CSE")

student1.display()
```

