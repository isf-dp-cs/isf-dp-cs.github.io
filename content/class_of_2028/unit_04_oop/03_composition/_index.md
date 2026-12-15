---
title: "03. Composition" 
bookFlatSection: false
weight: 40
# bookCollapseSection: true
# draft: true
---

# Composition

This lab introduces the ideas of composition. 

---

## Syllabus Topics [HL]
- **B3.2.4** Explain the role of composition and aggregation in class relationships.


## Key Vocabulary

| Word | Definition |
| :--- | :--- |
| **Composition** | One object is composed of one or more objects, and the composed objects cannot exist without the container object .|


---

# [0] Set up

{{< code-action "Clone your repo in the correct folder." >}} Be sure to replace `yourgithubusername` with your actual username. 
```shell
cd ~/desktop/dpcs/unit04_oop
git clone https://github.com/isf-dp-cs/lab_composition_yourgithubusername
```

{{< code-action "In the Terminal, type the following command to open the lab folder." >}}
```shell
cd lab_composition_yourgithubusername
```

---

# [1] Card Game

**It is up to you to implement a playable card game.** A card `Game` is composed of `Hand` and a `Deck`. If the `Game` ends, so does the `Hand` and the `Deck`.

One option for your card game is Blackjack. A `Blackjack` class ties all of the pieces together into a cohesive game. The `Blackjack` class is an example of `composition` and is represented with the fille diamond. The `Blackjack` class is composed of `Deck` and a `Hand` and does not exist without them. 

{{< mermaid >}}

classDiagram
    class Card { 
    }


    class Deck { 
    }


    class Hand {
    }

    class Blackjack {
        - __deck: Deck
        - __human: Hand
        - __computer: Hand
        - __num_rounds: int
        + \_\_init__()
        + deal_cards() None
        + computer_turn() None
        + check_bust(Hand) bool
        + play() None

    }  

        Card --o Hand 
        Card --* Deck 
        Deck --* Blackjack
        Hand --* Blackjack 
   
{{< /mermaid >}}

In games, the different actions are decomposed into different methods. Then, there is a driver method like `play()` that is responsible for the game logic and serves as the main loop. It would call on all the methods in the correct, logical order. 

Here are a few ideas ordered by difficulty. You may choose a game no included on this list.
- [war](https://bicyclecards.com/how-to-play/war)
- [blackjack](https://bicyclecards.com/how-to-play/blackjack)
- [Uno](https://service.mattel.com/instruction_sheets/42001pr.pdf)
    - this would require you to edit the `Card` class and consider special cards like draw 2, reverse, and wild

✏️ **Plan your game class using a `mermaid` diagram: [mermaid.live](https://mermaid.live)** Then, copy & paste the mermaid code into your `README.md` file.

Here is an mermaid code used to create the UML diagram above:

```shell
classDiagram
    class Card { 
    }

    class Deck { 
    }


    class Hand {
    }

    class Blackjack {
        - __deck: Deck
        - __human: Hand
        - __computer: Hand
        - __num_rounds: int
        + \_\_init__()
        + deal_cards() None
        + check_bust(Hand) bool
        + determine_winner() None
        + play() None

    }  

        Card --o Hand 
        Card --o Deck 
        Deck --* Blackjack
        Hand --* Blackjack 
```

💻 **Construct code for your game in `game.py`. The `Card`, `Hand`, and `Deck` have all been provided for you.** 
- For additionally complexity, you can include a `computer_turn()` method so it's Player v. Computer. It's up to you to come up with a smart or dumb computer algorithm. 


📅 **It is due at the end of class on the Thursday HL class, Dec 17.**


---

# [2] Deliverables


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