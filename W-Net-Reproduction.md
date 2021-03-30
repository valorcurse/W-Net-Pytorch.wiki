Like the [repo this was forked from](https://github.com/gr-b/W-Net-Pytorch), this is an implementation of the [W-Net paper](https://arxiv.org/abs/1711.08506). Our goal is to reproduce the paper and its results (though, without postprocessing). We also perform some ablation studies. This documentation offers a way to reproduce our results and shows and explains our findings.

W-Net aims for unsupervised image segmentation. Its architecture consists of two consecutive u-net Architectures. With a loss function over the first. The u net architecture is an autoencoder that does contractions with an expansion directly after. The contraction is a forwards step in the architecture that down convolutes several times. This extracts the image features, which are used to create segmentation and for reconstruction of the original image.


### Ablation: soft-n-cut Implementation Variation
Due to the difficulty and the differences with which soft n cut can be implemented, there will be many differences in training and evaluating the results

### Ablation: Training More and Training on Less
We trained the model on multiple datasets. Of course, not all datasets are created equal. Some have large images, other have smaller images. Some are rectangular, some square. For this reason,  cropping is required when training W-Net. It expects 224*224 images. Then there is the size of the dataset. The model was trained on VOC2012, a set of 17,000 images. Now, what happens when training on a subset of these images?

### Combining Both Ablations to Aim for High Scoring Benchmarks
[todo: I want to implement some metric evaluation and compare some well-performing experiments]