---
title: "03. Composition" 
bookFlatSection: false
weight: 40
# bookCollapseSection: true
draft: true
---

# Composition

This lab introduces the ideas of composition. 

---

## Syllabus Topics [SL]
- **B3.1.2** Construct a design of classes, their methods and behaviour.
- **B3.1.4** Construct code to define classes and instantiate objects.

## Syllabus Topics [HL]
- **B3.2.2** Construct code to model polymorphism and its various forms, such as method overriding.
- **B3.2.4** Explain the role of composition and aggregation in class relationships.


## Key Vocabulary

| Word | Definition |
| :--- | :--- |
| **Composition** | One object is composed of one or more objects, and the composed objects cannot exist without the container object .|
| **Operator Overloading** | When an operator like `+` `<` `>=` behaves differently based on the types of objects it's operating on. This is an example of polymorphism. |



---

# [1] Set up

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

# [2] Card Game

It is up to you to create a game 

: Blackjack 

The `Blackjack` class ties all of the pieces together into a cohesive game. The `Blackjack` class is an example of `composition` and is represented with the fille diamond. The `Blackjack` class is composed of `Deck` and a `Hand` and does not exist without them. 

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
        + \_\_init__()
        + deal_cards() None
        + computer_turn() None
        + play() None
        + check_bust(Hand) bool
        + determine_winner() None
    }  

        Card --o Hand : has a
        Card --o Deck : has a
        Deck --* Blackjack : part of
        Hand --* Blackjack : part of
   
{{< /mermaid >}}



💻 **In blackjack.py, construct each method to build a working game.** Read the docstrings to ensure the method works as expected. 
- `deal_cards()` - deals 2 cards each to the computer and the human
- `computer_turn()` - if the computer's hand's total rank is less than 16, randomly deal up to 2 cards
- `check_bust(player)` - check if a given player's total rank is over 21 and return True/False
- `determine_winner()` - prints a message communicating if the human or computer won, including the corresponding total ranks.
- `play()` - play a round of blackjack. 

💻 **Run `blackjack.py` to play the game and test as you construct each method.**




As you may have realized, our Blackjack game is not totally accurate to the [official rules](https://bicyclecards.com/how-to-play/blackjack). It is up to you improve the game with the following updatesand decide how to implement them: 
- Cards with a rank of `10-13` should always score for `10`
- The Card with a `1` rank is an Ace. It should count as `11` if the total value of the hand is equal to or less than `10`. 
- Allow the player to play multiple rounds of Blackjack. At the end of each round, add the Cards from their Hand, back into the deck.




---

# [6] Deliverables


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