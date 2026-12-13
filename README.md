# Flower Classifier

A TensorFlow and Keras image classifier that identifies five types of flowers: daisies, dandelions, roses, sunflowers, and tulips.

I trained two convolutional neural networks on 3,670 photos using an 80/20 training and validation split. The baseline reached **48.77% validation accuracy**, and the second model reached **62.26%** by keeping more information about where features appeared in the image.

To reproduce the training, extract `flower_photos.tgz` in the project folder and run the notebook. To classify a new photo, load `flower_classifier.keras` and use `class_names.json` to map the prediction to a flower name.