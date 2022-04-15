## Motivation

Giving the model whole dataset as input and expecting it to learn
1. How to choose informative pixels representing the digits from noisy background
2. How to add a classification label to the data sample once the informative pixels have been detected          <br>

simultaneously can be challenging. It has been shown that weight initialisation using pre-training techniques can help the models to perform better and converge faster on the given tasks.

## Pre Training task details

For this task, I considered the following pre-training strategy:
- Split a 4000px image into 4 1000px images. So for pret-raining, each data point consists of 4 images.
- Each data point can have *either of* the 2 below labels:
  1. All 4 images have been flipped (This is being done 40% of the time in [current implementation](https://github.com/harshraj22/ultramnist/blob/32b4d8e5f655454da82f59d2f7864c69b298ff56/data_loader/pretraining_data_loader.py#L69))
  2. All 4 images have been rotated by either of [-90, 0, 90] degrees (This is being done 60% of the time in [current implementation](https://github.com/harshraj22/ultramnist/blob/32b4d8e5f655454da82f59d2f7864c69b298ff56/data_loader/pretraining_data_loader.py#L69))

For pre-training task, each image can be though of being passed sequentially through the model. The [mean of outputs of the logits](
https://github.com/harshraj22/ultramnist/blob/32b4d8e5f655454da82f59d2f7864c69b298ff56/pretrain/self_supervised.py#L124) for each image is taken for a data point. Finally, softmax is taken to get the model's prediction for the given data point.

<img width="989" alt="image" src="https://user-images.githubusercontent.com/46635452/163427464-80edac96-e755-45a3-9419-055841cee4ef.png">

## Model Settings

Since there is a trade off in resizing the image (if image is resized too much, small digits will not be visible while if image size is left to be large, we will have to reduce batch size significantly as well as also have to compromise with very small models). Keeping this in mind, I started with using MobileNet-v3 Small as the base model for this task. Since the initial layer of this model expects an image of 3 channels, first layer was modified and its [weights were manually copied](https://github.com/harshraj22/ultramnist/blob/32b4d8e5f655454da82f59d2f7864c69b298ff56/models/mobilenetv3.py#L239) from the existing pretrained model.

## Training Details:

For pretraining task, `AdamW` optimizer was used with `ReduceLROnPlateau` Learning rate schedular. The input images were normalized with `mean = (0.1307,), std = (0.3081,)`. 80% of the dataset was used for training, and 20% for validation.

Popular checks like 
1. Overfits one batch
2. All weights are getting changed
3. Didn't forget to call `optimizer.zero_grad( )`, `model.eval( )`
4. No Mixing of training and testing data

were done to ensure there is no bug in implementation.