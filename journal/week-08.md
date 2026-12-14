## Journal Week 8

### Checkpoint 1

Image classification can help with organizing large image databases into categories, can be used to tag images, and to select images based on a text-query. It cannot 

### Checkpoint 2:

Annunciation scenes do not contain a baby Jesus, nativity scenes do. Jesus is on a cross only in crucifixion scenes.

### Checkpoint 3:

For distinguihsing features, I choose baby Jesus. Easy should where Jesus is prominent and visible (nativity_test_003.jpg), hard will be where he is obscured (nativity_test_004.jpg).

### Checkpoint 4:

Done.

### Checkpoint 5:
three examples:
annunciation_test_003.jpg remained Annunciation, but its score fell from 93% to 51%, Crucifixion received 49%.
nativity_test_004.jpg changed from Nativity (97%) to Crucifixion (49%).
nativity_test_006.jpg changed from Nativity (94%) to Crucifixion (85%).

Overall, crucifixion complicated things, as expected with a third category. Nativity and crucifixion appear to be more confusible than annunciation and crucifixion, but that could be a blip because of the low training data count.

### Checkpoint 6:

nope, have already done the extension.

### Checkpoint 7:

tried it with empty model C rows, did not work, included model C results, worked.

### Checkpoint 8:

Tested on model C.

Painting (nativity_painting_001.jpg): 80% annunciation, 0% (!) nativity, 20% crucifixion.
Sculpture (Krippenspiel, nativity_sculpture_001.jpg): 100% crucifixion.
Photo (nativity_foto_001.jpg): 100% crucifixion.
Woodcut (nativity_woodcut_custom.jpg): 100% annunciation.

The model performs badly and gets nothing right, whilst being very confident in its decisions.

### Final Questions:

What image material and categories did I work with?

I worked with (later cropped) pictures of woodcuts, that had to be sorted into three categories: Annunciation, Nativity and Crucifixion scenes.

What transformations occurred between historical object and model input?

Images were (basically) tagged, certainty scores were added. This did not change what each woodcut shows, but made them (at least for crucifixions) groupable, at least in theory. Models performed not that well when confronted with challenging images or entirely new images.

What did the confusion matrix make visible?

The matrix made visible false negatives and true positives and, by proxy, true negatives and false positives.

Which false positive or false negative was most informative, and why?

False negatives when the cross was cropped by teachable machine were very illustrative. A result is only as good as the training data.

How did I deliberately break the model?

By using scenes that were not in the data, and that were not woodcuts or had another style of woodcut (see #8).

What does the model appear to have learned, and what evidence supports that inference?

It appears to have learned that a horizontal line atop a long vertical line means crucifixion (which can be true, but also untrue). The high identification scores for actual crucifixion scenes support his, but also the jump in crucifixion scores when the training data was introduced where the previous model was more certain.

The model can be improved by having more training data. Even better would be an option to score if an image was classified correctly or not, and whether it was a false positive or negative.