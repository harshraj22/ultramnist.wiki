After [pre-training](https://github.com/harshraj22/ultramnist/wiki/Pre-Training), the weights for most of the layers were retained in the final model. 

## Training Details:

Most of the weights from pre-training model were frozen during training of the final model. I used `AdamW` for training the final model with 7e-3 as learning rate for untrained classification layer, and 1e-3 for finetuning the two pre-trained layers just before classification layer. Rest all weights were frozen. `ReduceLROnPlateau` was used as a Learning rate schedular with `min_lr=4e-5, patience=2, factor=0.6`. Similar to pre-training, images were normalized with `mean = (0.1307,) and std = (0.3081,)`. 

Having proven its significance, [stochastic weight averaging](https://pytorch.org/docs/stable/optim.html#stochastic-weight-averaging) was also explored (but not used finally) during the training of final model. Finally, the model's learnings were visualized using [Integrated gradients](https://github.com/harshraj22/ultramnist/tree/master/explain) from [captum](https://captum.ai/)

