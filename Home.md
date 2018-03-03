Welcome to the FFXIV-Crafting-Buddy wiki!

This project solves the problem of crafting in Final Fantasy XIV.  Given a set of crafter characteristics, a recipe, the state of the craft, and values for HQ outputs, NQ outputs and materials, it calculates the optimal action to take.  It is sensitive to whether previous actions have succeeded or failed and to the current condition of the craft.  It is NOT just a macro generator - it is a real time crafting optimizer.  

The solution uses the Double DQN approach developed by Hasselt, Guez and Silver (2016).  The wikipedia page for this type method is a bit sparse: https://en.wikipedia.org/wiki/Q-learning#Double_Q-learning.  If you are interested in the method, I suggest starting with the Deep Mind 
