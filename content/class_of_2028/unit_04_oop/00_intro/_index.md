---
title: "00. Intro" 
bookFlatSection: false
weight: 10
# bookCollapseSection: true
# draft: true
---

# Intro to Object Oriented Programming (OOP)

This lab introduces object oriented programming (OOP).

---
## Syllabus Topics [SL]
- **B3.1.2** Construct a design of classes, their methods and behaviour.
- **B3.1.4** Construct code to define classes and instantiate objects.


## Key Vocabulary

| Word | Definition |
| :--- | :--- |
| **Object Oriented Programming** | A style of programming that creates objects using classes, allowing for bundling of variables and functions.  |
| **Class** | A template or blueprint for creating objects. The class defines the attributes and methods.  |
| **Constructor** | A method that creates a new object of a class and initializes the values of the attributes.|
| **Object** | A specific instance of a class that has its own instance variables/attributes. |
| **Instantiation** | The process of creating a new instance of a class (aka a new **object**), by calling its constructor. |
| **Methods** | Functions that belong to a class. |
| **Attributes** | Variables that belong to an object. |
| **Private Attribute** | Accessible only within its own class. |
| **Public Attribute** | Accessible to any code in program.  |
| **Accessor methods** | Aka **Getters**. Methods that are used to return the private attributes.  |
| **Mutator methods** | Aka **Setters**. Methods that are used to update the private attributes.  |
| **Static Attributes/Methods** | Attributes or methods that belong to the class, not the individual objects. |

---

# [0] Set up


{{< code-action "Go to your" >}} `dpcs` **folder** and create a new folder for this unit.

```shell
cd ~/desktop/dpcs/
mkdir unit04_oop
cd unit04_oop
```

{{< code-action "Clone your repo. This will copy it onto your computer." >}} Be sure to replace `yourgithubusername` with your actual username. 
```shell
git clone https://github.com/isf-dp-cs/lab_oop_intro_yourgithubusername
```

{{< code-action "In the Terminal, type the following command to open the lab folder." >}}
```shell
cd lab_oop_intro_yourgithubusername
```

{{< code-action "Enter the Poetry Shell to start the lab." >}} As a reminder, we will run this command at the start of each lab, but only when we are inside a lab folder.
```shell
poetry shell
```

{{< aside "Exiting the poetry shell" >}}
When you want to exit the shell, you can type `exit` or `^D`
{{< /aside >}}

---

# [1] UML & Class Definition

**This is a UML (unified modelling language) class diagram.** It is used to represent a class, its attributes, and methods.

{{< mermaid >}}

classDiagram
    class Song {
        - title: string
        - artist: string
        - album: string
        - popularity: integer
        - isExplicit: boolean
        - genre: string
        - length: float
        - energy: float
        - loudness: float
        - valence: float
        + _ _ init_ _(title, artist, album, popularity, isExplicit, genre, length, energy, loudness, valence)
        + accessor methods  ()
        + _ _ str_ _()
    }

{{< /mermaid >}}

- First row is the name of the class
- Second row is the attributes
- Third row is the methods
- The `+` or `-` indicates if the attribute/method is public or private

📖 **Here is the Python representation of the `Song` class.**
- `__init__` - is the constructor
- `self.__title` - is one of the the private attributes
- `get_title()` - is one of the public accessor methods
```python
class Song:
    def __init__(self, title, artist, album, popularity, isExplicit, genre, length, energy, loudness, valence):        
        self.__title = title
        self.__artist = artist
        self.__album = album
        self.__popularity = popularity
        self.__isExplicit = isExplicit
        self.__genre = genre
        self.__length = length
        self.__energy = energy
        self.__loudness = loudness
        self.__valence = valence

    def get_title(self):
        return self.__title

    # all other accessor methods
```


💻 **Take a look at the `Song` class and test its methods at the bottom of the file:** `python song.py`

```python
s = Song('Someone To You', 'BANNERS', 'Where The Shadow Ends', 79, 0, 'indie', 219801, 0.903, -5.497, 0.652)


print(s.get_title())
length = s.get_length()
print(length)
print(s.__title)        # why does this cause an error?
```


--- 


# [2] Query Songs

In `query.py`, there are six functions to query the list of `Song` objects.

💻 **Construct code for each function. Read the docstring to learn its functionality.** After completed each function, test it at the bottom of the file to ensure it works as expected. 

- `getAllGenre(song_list)`
- `getRandomSongGenre(song_list, target_genre)`
- `getSongByTitle(song_list, target_title)` - use linear search
- `sortPopularity(song_list)` - use bubble sort
- `sortValence(song_list)` - use selection sort
- `getSongByPopularity(song_list, target_popularity)` - use binary search

{{< aside >}}

A typical Paper 2 question is to sort or search using objects. It requires you to compare using the accessor methods.

{{< /aside >}}

---

# [3] BankAccount Class 

This is the UML for a `BankAccount`. 

{{< mermaid >}}

classDiagram
    class BankAccount {
        + interest_rate: float$
        - name: str
        - balance: float
        - account_number: int
        - pin_number: str
        + _ _ init_ _(str)
        + _ _ str_ _() str
        + get_name() str
        + get_account_number() str
        + get_balance() float
        + set_name(name: str) None
        + deposit(value: float) None
        + withdraw(value: float) bool
        + apply_interest() None
    }
{{< /mermaid >}}

## Static Attribute

**<u>`interest_rate`</u> is a static attribute. It belongs to the class, not the individual object.** They are shared across all objects of the class. It is used to ensure all bank accounts have the same interest rate.

To define a static attribute, it goes above the constructor. 

```python
class BankAccount:
    # Class (static) attribute shared by all instances
    interest_rate = 0.05

    def __init__(self):
        self.interest = BankAccount.interest_rate * 2      
```

To use static attribute/methods:
```python
# using a static variable
BankAccount.__interest_rate = 0.05
print(BankAccount.__interest_rate)
```

## Construct

💻  **Create a new file `bank_account.py` and construct code for the BankAccount class from the UML.** 
- Consider, how should the `pin_number` be implemented into the methods? How is it used in real life? 


💻 **Test your finished Bank by completing the following steps!** Print after each step.

- Create 10 bank accounts using a loop 
    - the `name` should be `Account X` with X being a number from 1-10
- Deposit a different random amount into each account
- Apply interest to each account 
- Withdraw 10% of each account's balance from their account

---

# [4] Deliverables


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
