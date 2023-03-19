A dataset is a collection of data (here pictures) that represent your concepts, and that will be taught to your model.
It is composed of :
- Instance data (pictures of what you want to train)
- Regularization data or Class data (pictures of diverse other things)
# Dataset size
A dataset size can greatly vary :
- training on a single subject concept, you usually train between 5 and 20 pictures.
- training on a style concept, you use from 50 to 200 pictures.
- full Fine-Tuning a model, you train on multiple thousands pictures. Each concept included is to be treated at least like a single concept would, with around 20 to 50 pictures each.
# Captioning
Each picture has a caption linked to it. It can be the name of the file itself, or a text file placed alongside the picture. It contains tokens that should describe the picture.
There are different approach to captioning :
- Single token caption. By naming each picture with a single token, the "instance prompt", you will focus the training on the concept, and train faster.
- Multi token caption. By describing multiple elements in the picture, you split the attention of the training, and train more concepts at once. This also helps to reduce the impact of a recurring feature in your dataset.
- Full sentence caption. Using a full sentence as a caption is a particular case of multi token, when you want to train on lots of tokens at once. This is mostly useful in full Fine-Tuning
# Dataset diversity
Training on a dataset is asking for the recurring features to be learned and associated with your token. Because of this, it's extremely important to not have unwanted recurring features.
For example, if all pictures are taken in daylight, or if half the characters wear a tie, those features will be learned. In particular, repeating motifs, or text, will get picked up very fast and can harm the quality of your training.
The good approach is to try to not have any duplication of any kind, and keep everything that shouldn't be learned changing.
This can be a difficult task, and you may need to come back to this step once you finish your training and see biases in the results

[Nitrosocke's guide](https://github.com/nitrosocke/dreambooth-training-guide/blob/main/README.md)