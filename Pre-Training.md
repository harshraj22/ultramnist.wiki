Giving the model whole dataset as input and expecting it to learn
1. How to choose informative pixels representing the digits from noisy background
2. How to add a classification label to the data sample once the informative pixels have been detected          <br>

simultaneously can be challenging. It has been shown that weight initialisation using pre-training techniques can help the models to perform better and converge faster on the given tasks.

For this task, I considered the following pre-training strategy:
- Split a 4000px image into 4 1000px images. So for pret-raining, each data point consists of 4 images.
- Each data point can have *either of* the 2 below labels:
  1. All 4 images have been flipped 
  2. All 4 images have been rotated by either of [-90, 0, 90] degrees