Like the [repo this was forked from](https://github.com/gr-b/W-Net-Pytorch), this is an implementation of the [W-Net paper](https://arxiv.org/abs/1711.08506). Our goal is to reproduce the paper and its results (though, without postprocessing). We also perform some ablation studies. This documentation offers a way to reproduce _our_ results and shows and explains our findings.

<video width="320" height="240" controls>
  <source src="https://thumbs.gfycat.com/DarlingLightArcticseal-mobile.mp4" type="video/mp4">
Your browser does not support the video tag.
</video>

### The W-Net Model in Short
W-Net aims for unsupervised image segmentation. Its architecture consists of two consecutive U-Net Architectures. With a loss function over the first. The U-Net architecture is an autoencoder that does contractions with an expansion directly after. The contraction is a forwards step in the architecture that down convolutes several times. This extracts the image features, which are used to create segmentation and for reconstruction of the original image.

### W-Net Theory, Points of Attention and Pitfalls
To understand the behaviour of the W-Net model, we look at the way 
![W-Net Structure](https://i.imgur.com/2srQC5O.png)
**Figure x:** W-Net architechture, 

#### Mode Collapse
[!weet niet of het ook mode collapse heet buiten GAN, maar is to the point?]
One of the training runs was done with a dropout rate of 0.1. 

![mode collapse](https://i.imgur.com/JgWSXa7.png)
**Figure x:** An intermediary result from our training.


### Our Setup and Code Replication
The W-Net paper did not publish the code they work with directly. The community is left to reproduce the results by implementing their own W-Net. The actual architecture stemming from the U-Net concept, has a simple implementation and is based on deep learning standards. Mostly existing of convolutions and pooling, the structure from figure 1 can be implemented without much trouble. Reconstruction loss is also fairly straight forward, our implementation uses the [binary cross entropy from PyTorch](https://pytorch.org/docs/stable/nn.functional.html#binary-cross-entropy). 
![learning model depiction](https://i.imgur.com/XYpchw7.png)
**Figure x:** The idea of the W-NET in our circumstances.
![gif](https://cdn.discordapp.com/attachments/567333177375457280/832244322513846293/wnet.gif)


### Ablation: soft-n-cut Implementation Variation
Ideally, a normalized cut (n-cut) would be used to segment the image and use this as a backbone for the segmentations. That is, the segmentation loss is calculated against the value of the n-cut.
Due to the difficulty and the differences with which soft n cut can be implemented, there will be many differences in training and evaluating the results

### Ablation: Training More and Training on Less
We trained the model on multiple datasets. Of course, not all datasets are created equal. Some have large images, other have smaller images. Some are rectangular, some square. For this reason,  cropping is required when training W-Net. It expects 224*224 images. Then there is the size of the dataset. The model was trained on VOC2012, a set of 17,000 images. Now, what happens when training on a subset of these images?

#### Running Test Evaluations on Different Datasets
After training...

### Combining Both Ablations to Aim for High Scoring Benchmarks
[todo: metric evaluation and compare some well-performing experiments]