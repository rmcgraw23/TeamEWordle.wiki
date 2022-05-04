Welcome to the TeamEWordle wiki!

# Summary 
This is our final project that is based on the word game Wordle. In this game, each time you start a random word is picked and you have 6 guesses to guess what the word is. Each time you guess you will receive feedback on each of the letters in the word you guessed if it is a valid word. If the letter does not turn color the letter is not in the word, If the letter turns yellow the letter is in the word but not in the correct place, and if the letter turns green then that means the letter is in the word and in the correct position.

# Condition Compilation
For conditional Compilation, go inside WordleGameWindow.cbp and change the #define level_1 to something other than level_1.

# Dictionary Storage
We chose to use a vector to store the dictionary of words. We chose this mainly because we have worked with vectors before and they have all of the functionality that we needed to use for the dictionary.

# Screen Capture
![gameplay](https://user-images.githubusercontent.com/93340660/166621346-eba52ba6-c77d-4f36-84a9-f34e0ca77ac9.png)

# Wow Factor
Added a progress bar at the top of the screen that shows you how many guesses you have remaining until you lose

# Bugs 
When using a keyboard to type, the on screen keyboard will not change colors. 
When backspacing if a key is entered that isnt on the on screen keyboard, I believe the program will crash.
I am sure there are more bugs to be found.
