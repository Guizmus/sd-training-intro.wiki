# What is a concept ?
A concept is anything you want to teach to the model, anything that you have enough graphical representation to show and train the model on.
It falls under two categories : Subjects and Styles.
# How many concepts can I train at once ?
There is no hard limit to that, but the more concepts you add, the harder it can get to train them all effectively, and the longer the training will take.
As models don't grow in size during training, the longer you train, the bigger the hit will be on what your model knew before.
Training on other things too (regularization/class data) can help prevent this effect to a certain point.
# Full Fine-Tuning
Usually, you train only on a few concepts at once. Full Fine-Tuning, on the contrary, aims at training the whole model on every concept it can. It requires an enormous dataset to do correctly and keep all concepts high quality.