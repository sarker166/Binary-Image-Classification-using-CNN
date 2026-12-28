## Dataset

For this project, I used the *Cats and Dogs Classification Dataset**, which contains approximately 25,000 images of cats and dogs. The goal is to train a CNN model to distinguish between these two classes.

**Dataset details:**
- **Name:** Dogs vs. Cats
- **Total images:** Approximately 25,000
- **Task:** Binary image classification
- **Classes:** Cat and Dog
- **Image size:** 128 × 128 pixels

The dataset is not included in this repository because of its large size. However, you can download it from [Kaggle – Dogs vs. Cats](https://www.kaggle.com/datasets/bhavikjikadara/dog-and-cat-classification-dataset).

### Dataset Split

I first split the dataset into 80% training data and 20% testing data. Then, I further divided the training portion into 80% training data and 20% validation data.

Before feeding the images into the CNN, I resized them to 128 × 128 pixels and normalized them as part of the preprocessing step.
