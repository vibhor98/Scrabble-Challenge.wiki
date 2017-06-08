Welcome to the Scrabble-Challenge wiki!
## ******Project Description******

This Wiki page deals with the detailed description of our project. Scrabble is a mind game which seems quite tough to normal people like us but with the help of the cheat which we have prepared one can easily win this game.In short,the program takes the rack of words as the input and outputs all the possible valid words as per the English dictionary along with the Scrabble scores. It will make the act of playing the game so easy and can solve the difficult situations that demands adequate thinking.

So let's get started....

__Step 1: Taking input__

This programs starts by taking any random string provided by the user as it's input{*Returns an error if the user does not enters a string!!!*}. Using that string the player has to create some words.

__Step 2: Checking the validity of the words__

*We have used the very popular sowpods.txt file to check for the validity of the words as this dictionary contains all the possible words in English.* The word list is made by retrieving each word from the file sowpods.txt. Then the script compares the letters of every word in the word list with the rack entered by the user. If all the letters of that word is available in the rack, then it's a valid word that can be made out of the rack entered. The code also takes care of the repeated letters of the string entered, so as to ensure that it does not lead to the formation of a wrong word.

__Step 3: Scoring__

If the word formed is checked as valid then scores are awarded as follows:


1 Point - A, E, I, L, N, O, R, S, T and U.


2 Points - D and G.


3 Points - B, C, M and P. 


4 Points - F, H, V, W and Y.

 
5 Points - K.

 
8 Points - J and X.

 
10 Points - Q and Z.


__Step 4:Game Ends__

The final step is where the list of valid words along with their scrabble score is displayed. The player has to select the word which has the highest scrabble score in order to earn the maximum points.


___Bingo!!!These basic steps can help anyone win this mind game easily.___

Here is the link to the problem --  http://wiki.openhatch.org/Scrabble_challenge