# Comp120_project2 

By Hunter and Audrey

**This project is a recreation of the game "Simon Says", replicated and simplified through an Ardunio Uno circuit.**

The goal of the game is to get through as many levels as possible by clicking the correct "left" and "right" buttons that light up their corresponding LED ("left" is the green LED and "right" is the red LED) while not running out of time, that "Simon" (the computer) says to do in 3 seconds. 

----

1. To begin the game click either of the buttons ("left" or "right"), the serial monitor should indicate that you correctly started the game by emitting the text "Game starting...", followed by Level 1 and what "Simon says" (the computer) that you have to press.
   
3. Each level has the same amount of letters you need to press, for example: Level 1 begins with one letter "L" for "left" or "R" for "right", then it progresses to 2 letters for Level 2 by adding another randomized letter to the Level 1 letter and the pattern continues, each level getting harder and harder.

----

* Example of what you'll see in your serial monitor once you've started the game:

<p align="center">
<img width="169" height="92" alt="Screenshot 2026-11-29 at 3 31 03 PM" src="https://github.com/user-attachments/assets/41aaa9a4-6b1c-4b59-8ec5-52f135eb5042" />
</p>

---

* "LED sequence: R" means Simon says press the button "R", if you pressed it correctly it'll show up after "You pressed: R " and move onto the next level 

* However, if you pressed the incorrect letter that Simon did not say, Simon will say "Wrong! Game over!" and the game will automatically end

* Additionally, if you take too long to click either button (3 seconds), Simon will say "Time's up! Game over!" and your game will automatically end, forcing the user to think quickly



----


* Labelled simulation on Tinkercad of the complete circuit diagram:

<p align="center">
<img width="692" height="581" alt="Screenshot 2026-11-29 at 1 21 26 PM" src="https://github.com/user-attachments/assets/557cfdb7-4e83-4012-bcdb-cfe664609d8e" />
</p>


* Un-labelled simulation on Tinkercad of the complete circuit diagram:

<p align="center">
<img width="715" height="597" alt="Screenshot 2026-11-29 at 11 17 53 AM" src="https://github.com/user-attachments/assets/2700cb52-9ca5-4941-b7e4-e0513127969a" />
</p>

* Physical hardware circuit:
  
<p align="center">
<img width="1448" height="2047" alt="5609" src="https://github.com/user-attachments/assets/671a312c-e3c1-480c-9ec4-c5bdaa8f6e13" />
</p>



Good luck!
