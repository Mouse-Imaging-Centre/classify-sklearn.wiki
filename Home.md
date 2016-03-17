Welcome to the classify-sklearn wiki!

### Simple tissue classification

One way to perform tissue classification using MINC files is by creating .tag files that contain markers for the different tissue types. This can be done using Display, part of the minc-toolkit: https://github.com/BIC-MNI/minc-toolkit-v2 or https://github.com/BIC-MNI/minc-toolkit. If you have created tag points for your set of training data, this is how you can train a Bayesian classifier:

    classify_sklearn_fit \
    --classifier bayes \
    input_1_tags.tag input_1_intensities.mnc \
    input_2_tags.tag input_2_intensities.mnc \
    ...
    input_n_tags.tag input_n_intensities.mnc \
    bayes_intensity_classifier.train

Given new data, this is how you would classify it:

    classify_sklearn_predict \
    bayes_intensity_classifier.train \
    new_data_intensities.mnc \
    new_data_intensities_classified.mnc

### Tissue classification with spatial prior

Continuing with the previous example, you might have some spatial prior you want to add as a prior for the classifier. This can be done as follows:

    classify_sklearn_fit \
    --classifier bayes \
    input_1_tags.tag input_1_intensities.mnc input_1_spatial_prior.mnc \
    input_2_tags.tag input_2_intensities.mnc input_2_spatial_prior.mnc \
    ...
    input_n_tags.tag input_n_intensities.mnc input_n_spatial_prior.mnc \
    bayes_intensity_classifier_with_spatial_prior.train

Given new data, this is how you would classify it:

    classify_sklearn_predict \
    bayes_intensity_classifier_with_spatial_prior.train \
    new_data_intensities.mnc new_data_spatial_prior.mnc \
    new_data_intensities_classified.mnc


