I used the crafting simulator developed by doxxx to train this solution.  His solution is written in JavaScript, which I ported to Java.  I also use the recipe lists he supplies on his site.  I am very grateful to him for [making his code public](https://github.com/doxxx/ffxiv-craft-opt-web) and saving me a ton of work. 

The FFXIV Crafting Buddy uses the Double DQN approach developed by Van Hasselt, Guez & Silver (2016).  This method is an improvement on the Deep Q-learning approach in Mnih et al (2015), which was famously used by Google DeepMind to beat Atari games based only on pixel input:

https://www.youtube.com/watch?v=V1eYniJ0Rnk

The [Wikipedia page for this method](https://en.wikipedia.org/wiki/Q-learning#Double_Q-learning) is a bit sparse.  If you are interested in the method, I suggest starting with the [DeepMind paper on which it is based](http://www.nature.com/nature/journal/v518/n7540/pdf/nature14236.pdf).  These papers also assume that the reader is familiar with the basics of [Q-Learning](https://en.wikipedia.org/wiki/Q-learning); if you are interested in learning about that, the Wikipedia page is a good place to start.  

References

Mnih, V., Kavukcuoglu, K., Silver, D., Rusu, A. A., Veness, J., Bellemare, M. G., ... & Petersen, S. (2015). Human-level control through deep reinforcement learning. _Nature, 518_(7540), 529.

Van Hasselt, H., Guez, A., & Silver, D. (2016, February). Deep Reinforcement Learning with Double Q-Learning. In _AAAI_ (Vol. 16, pp. 2094-2100).
