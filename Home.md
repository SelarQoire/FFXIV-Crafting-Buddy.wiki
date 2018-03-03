Welcome to the FFXIV-Crafting-Buddy wiki!

Thanks for coming to visit this page.  

This project solves the problem of crafting in Final Fantasy XIV.  Given a set of crafter characteristics, a recipe, other miscellaneous values, and the state of the craft, it calculates the optimal action to take.  It is sensitive to whether previous actions have succeeded or failed and to the current condition of the craft.  It also takes into account the relative values of HQ and NQ outputs and materials.  It is NOT just a macro generator - it is a real time crafting optimizer.  

The FFXIV Crafting Buddy uses the Double DQN approach developed by Van Hasselt, Guez & Silver (2016).  This method is an improvement on the Deep Q-learning approach in Mnih et al (2015), which was famously used by Google Deep Mind to beat Atari games based only on pixel input:

<iframe width="560" height="315" src="https://www.youtube.com/embed/V1eYniJ0Rnk" frameborder="0" allow="autoplay; encrypted-media" allowfullscreen></iframe>

The Wikipedia page for this method is a bit sparse: https://en.wikipedia.org/wiki/Q-learning#Double_Q-learning.  If you are interested in the method, I suggest starting with the Deep Mind paper on which it is based.  These papers also assume that the reader is familiar with the basics of Q-Learning; if you are interested in learning about that, the wikipedia page is a good place to start.  

References

Van Hasselt, H., Guez, A., & Silver, D. (2016, February). Deep Reinforcement Learning with Double Q-Learning. In AAAI (Vol. 16, pp. 2094-2100).

Mnih, V., Kavukcuoglu, K., Silver, D., Rusu, A. A., Veness, J., Bellemare, M. G., ... & Petersen, S. (2015). Human-level control through deep reinforcement learning. Nature, 518(7540), 529.
