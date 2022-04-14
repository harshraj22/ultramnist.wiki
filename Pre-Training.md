Giving the model whole dataset as input and expecting it to learn
1. How to choose informative pixels representing the digits from noisy background
2. How to add a classification label to the data sample once the informative pixels have been detected          <br>

simultaneously can be challenging. It has been shown that weight initialisation using pre-training techniques can help the models to perform better and converge faster on the given tasks.

For this task, I considered the following pre-training strategy:
- Split a 4000px image into 4 1000px images. So for pret-raining, each data point consists of 4 images.
- Each data point can have *either of* the 2 below labels:
  1. All 4 images have been flipped (This is being done 40% of the time in [current implementation](https://github.com/harshraj22/ultramnist/blob/32b4d8e5f655454da82f59d2f7864c69b298ff56/data_loader/pretraining_data_loader.py#L69))
  2. All 4 images have been rotated by either of [-90, 0, 90] degrees (This is being done 60% of the time in [current implementation](https://github.com/harshraj22/ultramnist/blob/32b4d8e5f655454da82f59d2f7864c69b298ff56/data_loader/pretraining_data_loader.py#L69))

For pre-training task, each image can be though of being passed sequentially through the model. The [mean of outputs of the logits](
https://github.com/harshraj22/ultramnist/blob/32b4d8e5f655454da82f59d2f7864c69b298ff56/pretrain/self_supervised.py#L124) for each image is taken for a data point. Finally, softmax is taken to get the model's prediction for the given data point.

<img width="989" alt="image" src="https://user-images.githubusercontent.com/46635452/163427464-80edac96-e755-45a3-9419-055841cee4ef.png">
