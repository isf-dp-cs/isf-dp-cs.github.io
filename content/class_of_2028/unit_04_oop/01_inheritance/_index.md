---
title: "01. Inheritance" 
bookFlatSection: false
weight: 20
# draft: true
---

# Inheritance

In this lab you will learn inheritance and create an OOP representation of an Events 

---


## Syllabus Topics [SL]
- **3.1.1** Evaluate the fundamentals of OOP.
    - Model real-world entities using OOP concepts: classes, objects, inheritance, encapsulation, polymorphism- **B3.1.4** Construct code to define classes and instantiate objects.

## Syllabus Topics [HL]
- **B3.2.1** Explain and apply the concept of inheritance in OOP to promote code reusability.
- **B3.2.2** Construct code to model polymorphism and its various forms, such as method overriding.

## Key Vocabulary

| Word | Definition |
| :--- | :--- |
| **Inheritance** | Where a class takes a copy of an existing class as its starting point for its attributes and methods. These can be overridden and extended upon. | 
| **Superclass / Parent class** | The original class that sets the standard behavior in an inheritance relationship. | 
| **Subclass / Child class** | The class that inherits attributes/methods from the superclass/parent class, and then extends it. | 
| **super()** | Refers to the superclass/parent class of the current class. This allows you to extend or override superclass methods, while invoking the superclass's functionality. | 
| **Override** | Changing how a method behaves, based on which kind of object it is called on. | 
| **Polymorphism** | When the same method behaves differently depending on the type of object it's working with.|

---

## Simple Inheritance Example 

Here is a simple example of a `Superclass` and a `Subclass`. Be sure to notice how `super()` is used in the `Dog` constructor and in `speak()`.

```python
class Animal:                           # Define Superclass
    def __init__(self, name):
        self.__name = name

    def speak(self):
        print(f"{self.__name} says hi!")

class Cat(Animal):                              # Define Subclass
    def __init__(self, name, color):
        super().__init__(name)
        self.__color = color

class Dog(Animal):                      # Define Subclass
    def __init__(self, name, breed):
        super().__init__(name)          # Invoke superclass's constructor
        self.__breed = breed

    def speak(self):
        super().speak()                 # Invoke the Superclass's speak method
        print("*bark bark*")             # Extends functionality


#####


a = Animal('Ringo')
a.speak()                               # "Ringo says hi!"
isinstance(a, Animal)                   # Returns True

c = Cat('George', 'red')
c.speak()                               # "George says hi!"
isinstance(c, Cat)                      # Returns True
isinstance(c, Dog)                      # Returns False
isinstance(c, Animal)                   # Returns True

d = Dog('Starr', 'Poodle')
d.speak()                               # "Starr says hi! *bark bark*"
isinstance(d, Dog)                      # Returns True
isinstance(d, Animal)                   # Returns True
```

---

# [0] Set up

{{< code-action "Clone your repo in the correct folder." >}} Be sure to replace `yourgithubusername` with your actual username. 
```shell
cd ~/desktop/dpcs/unit04_oop
git clone https://github.com/isf-dp-cs/lab_inheritance_yourgithubusername
```

{{< code-action "In the Terminal, type the following command to open the lab folder." >}}
```shell
cd lab_inheritance_yourgithubusername
```



---


# [1] UML Class Relationships

In this lab, you will implement multiple classes for a Event Management System.
- `Event()`
- `Concert()`
- `Sport()`
- `Wedding()`

📖 **Here is the UML diagram for the class relationships.** 
- The empty arrows represents an `inheritance` relationship 

{{< mermaid >}}

classDiagram
    class Event {
        - name: str
        - date: str
        - num_attendees: int
        - max_attendees: int
        + \_\_init__(name, date, max_attendees)
        + get_name()
        + get_date()
        + get_num_attendees()
        + get_max_attendees()
        + register_attendee()
        + \_\_str__()
    }

    class Concert {
        - artist: str
        - num_vips : int
        + \_\_init__(name, date, max_attendees, artist)
        + \_\_str__()
        + get_artist()
        + get_num_vips()
        + register_attendee(is_vip)
    }

    class Sport {
        + seat_number: int$
        - sport: str
        - home_team: str
        - away_team: str
        + \_\_init__(name, date, max_attendees, sport, home_team, away_team)
        + \_\_str__()
        + register_attendee() int
    }

    Event <|-- Concert: is a
    Event <|-- Sport: is a
{{< /mermaid >}}

---


# [2] Construct the Classes

Construct each method and ensure you properly reference the UML for the attributes and methods.

💻 **Construct the `Event` superclass.** 

💻 **Construct the `Concert` subclass.**
- `register_attendee(is_vip)` 
    - which superclass method should it invoke?
    - which unique attribute should it effect?

💻  **Construct the `Sport` subclass.** 
- `register_attendee()` - should return the current static `seat_number` and increase the static variable `seat_number`

{{< expand "Static variable Example" >}}

```python
class Sport(Event):
    seat_number = 0                     # initialize static attribute

    def __init__(self, name):
        super().__init__(name)

    def register_attendee(self):
        super().register_attendee()     # call's the Event method register attendee()
        Sport.seat_number += 1          # increases the static attribute
        return Sport.seat_number
```

{{< /expand >}}



✅ **Test each class and ensure all methods work as expected.**




---

# [3] Deliverables


{{< deliverables "Once you finish the lab, be sure to complete these two steps:" >}}

**📋 Update Syllabus Checklist:** Go to your **Syllabus Content Checklist** in your Google Drive and update it accordingly.

{{< code-action "Push your work to Github" >}}
- git status
- git add -A
- git status
- git commit -m "describe your code here"   
- git push
- remote

{{< /deliverables >}}

