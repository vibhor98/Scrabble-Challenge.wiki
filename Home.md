Welcome to the Scrabble-Challenge wiki!
## Project Description

The Python based project contains the script that serves as the cheat for the mind game `Scrabble`. The program takes the rack of words as the input and outputs  all the possible valid words as per the English dictionary along with the Scrabble scores. It will make the act of playing the game so easy and can solve the difficult situations that demands adequate thinking.  

The program makes use of `sowpods.txt` file, that contains every possible word in the English dictionary, to check for the validity of the word. To check whether the word is valid, it checks for that word in the word list. If that word is available in the list, then it’s a valid word and scores are awarded accordingly. The word list is made by retrieving each word from the file `sowpods.txt`. Then the script compares the letters of every word in the word list with the rack entered by the user. If all the letters of that word is available in the rack, then it's a valid word that can be made out of the rack entered. The program takes care of the repeated letters in the rack as well so that there is no scope of any error / wrong word.  

All the possible words are then appended to `valid_words` dictionary. At last, all the valid words along with the calculated Scrabble scores are displayed. The user can opt for the best word from the list inorder to earn the maximum score. 

Hurrah! Now even a dumb in the vocabulary can win the Scrabble.

Here is the link to the problem --  http://wiki.openhatch.org/Scrabble_challenge