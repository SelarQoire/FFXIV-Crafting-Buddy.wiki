Welcome to the FFXIV-Crafting-Buddy wiki!  Thanks for coming to visit this page.  

This project solves the problem of crafting in Final Fantasy XIV.  Given a set of crafter characteristics, a recipe, other miscellaneous values, and the state of the craft, it calculates the optimal action to take.  It is sensitive to whether previous actions have succeeded or failed and to the current condition of the craft.  It also takes into account the relative values of HQ and NQ outputs and materials.  It is NOT just a macro generator - it is a real time crafting optimizer.  If you are looking for a macro generator, I highly recommend using the [FFXIV Crafting Optimizer](http://ffxiv-beta.lokyst.net/#/simulator) developed by [doxxx](https://github.com/doxxx).  

This project is written in Java and has a simplistic UI.  [You'll need to have java installed to run it.](https://www.java.com/en/download/help/download_options.xml)  I may improve it in the future, port it to a website, or make a mobile app.  I'm also very happy to give control over such a project to another person.  

I used the crafting simulator developed by doxxx to train this solution.  His solution is written in JavaScript, which I ported to Java.  I also use the recipe lists he supplies on his site.  I am very grateful to him for [making his code public](https://github.com/doxxx/ffxiv-craft-opt-web) and saving me a ton of work. 

The FFXIV Crafting Buddy uses the Double DQN approach developed by Van Hasselt, Guez & Silver (2016).  This method is an improvement on the Deep Q-learning approach in Mnih et al (2015), which was famously used by Google DeepMind to beat Atari games based only on pixel input:

https://www.youtube.com/watch?v=V1eYniJ0Rnk

The [Wikipedia page for this method](https://en.wikipedia.org/wiki/Q-learning#Double_Q-learning) is a bit sparse.  If you are interested in the method, I suggest starting with the [DeepMind paper on which it is based](http://www.nature.com/nature/journal/v518/n7540/pdf/nature14236.pdf).  These papers also assume that the reader is familiar with the basics of [Q-Learning](https://en.wikipedia.org/wiki/Q-learning); if you are interested in learning about that, the Wikipedia page is a good place to start.  

If you play FFXIV and are on the Famfrit server, come say hi to me.  I am Selar Q'oire.  If you find bugs or have feature requests, send me a message here, in game, or on [Reddit](https://www.reddit.com/user/SelarQoire/).  

References

Mnih, V., Kavukcuoglu, K., Silver, D., Rusu, A. A., Veness, J., Bellemare, M. G., ... & Petersen, S. (2015). Human-level control through deep reinforcement learning. _Nature, 518_(7540), 529.

Van Hasselt, H., Guez, A., & Silver, D. (2016, February). Deep Reinforcement Learning with Double Q-Learning. In _AAAI_ (Vol. 16, pp. 2094-2100).


