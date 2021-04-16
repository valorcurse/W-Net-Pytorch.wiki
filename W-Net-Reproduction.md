Like the [repo this was forked from](https://github.com/gr-b/W-Net-Pytorch), this is an implementation of the [W-Net paper](https://arxiv.org/abs/1711.08506). Our goal is to reproduce the paper and its results (though, without postprocessing). We also perform some ablation studies. This documentation offers a way to reproduce _our_ results and shows and explains our findings.

### The W-Net Model in Short
W-Net aims for unsupervised image segmentation, a very popular problem which has been the subject of research for a long time. There are a few important studies that are relevant to, in particular *U-Net: Convolutional Networks for Biomedical Image Segmentation. Ronneberger, O. Fischer, P, Brox T (2015)* and *Normalized cuts and image segmentation. Shi, J. Malik, J (2000)*. U-Net is a model that is trained with labeled data and does supervised learning. W-Net does not require labeled data and learns without supervision. In this section, we outline the paper's idea.

#### W-Net Theory, Points of Attention and Pitfalls
To understand the behaviour of the W-Net model, we look at the idea an the way a W-Net model is constructed. Its architecture consists of two consecutive U-Net Architectures. With a loss function over the first. The U-Net architecture is an autoencoder that does contractions with an expansion directly after. The contraction is a forwards step in the architecture that convolutes the images and does max pooling several times. This extracts the image features, which are used to create segmentation and for reconstruction of the original image.
![W-Net Structure](https://i.imgur.com/2srQC5O.png)  
**Figure 1:** W-Net architechture, source: [W-Net paper](https://arxiv.org/abs/1711.08506).



### Our Setup and Code Replication

#### Reproduction Environment
The W-Net paper did not publish the code they work with directly. Therefore, the community is left to reproduce the results by implementing their own W-Net. The actual architecture stemming from the U-Net concept, has a simple implementation and is based on deep learning standards. Mostly existing of convolutions and pooling, the structure from figure 1 can be implemented without much trouble. Reconstruction loss is also fairly straight forward, our implementation uses the [binary cross entropy from PyTorch](https://pytorch.org/docs/stable/nn.functional.html#binary-cross-entropy). The domain of our learning setup is depicted in Figure 2.
![learning model depiction](https://i.imgur.com/XYpchw7.png)  
**Figure 2:** The idea of the W-NET in our circumstances.

We have trained the model on a Nvidia GeForce GTX 1070. Training the final model took around 3 days.

#### 

The following gif is a progression of our training.

![gif](https://cdn.discordapp.com/attachments/567333177375457280/832244322513846293/wnet.gif)  
**Gif 1:** Progression of training [watch on external site](https://gfycat.com/darlinglightarcticseal)

#### Mode Collapse
One of the training runs was done with a dropout rate of 0.1, while the paper has used 0.65. This yielded a bad outcome very quickly. As Figure 3 shows, each image segmentation is the same. This is sometimes referred to as mode collapse. We did not see this behaviour after using 0.65 as the dropout rate.

![mode collapse](https://i.imgur.com/JgWSXa7.png)  
**Figure 3:** An intermediary result from our training. The first row has training images, the second images shows the generated segmentation.

### Ablation: soft-n-cut Implementation Variation
Ideally, a normalized cut (n-cut) would be used to segment the image and use this as a backbone for the segmentations. That is, the segmentation loss is calculated against the value of the n-cut. This n-cut value is a strong condition in the W-Net model which which makes sure the segmentation is not overpowered by the reconstruction loss and as such, will be ineffective. In the code another problem arises, also discussed in the paper; the n-cut formula is not differentiable. This gives rise to the need for *soft-n-cut*, a differentiable version of n-cut.
[insert no-n-cut training loss image from paper & refer]
Due to the difficulty and the differences with which soft-n-cut can be implemented, there will be many differences in training and evaluating the results. Additionally, the n-cut calculation is very heavy and will impact learning time strongly.

In an earlier version of our code, we had a version of n-cut that all pixels to every other pixel.
[needs fact checks]
### Ablation: Training More and Training on Less
We trained the model on multiple datasets. Of course, not all datasets are created equal. Some have large images, other have smaller images. Some are rectangular, some square. For this reason, cropping is required when training W-Net. It expects 224*224 images. Then there is the size of the dataset. 

##### Training on BSDS500
[BSDS500[(https://www2.eecs.berkeley.edu/Research/Projects/CS/vision/grouping/resources.html) only has 500 images, which uses 300 images for training and 200 for testing. 
[ik weet niet wat de resultaten waren, hier stond augmentation nog aan?]

##### Training on CityScapes
The Cityscapes dataset gave a very poor output during the training sessions. Outputs remained gray for a long period, presumably due to the monotonous color scheme, that will cause the model only to converge after many epochs.

##### Training on VOC2021
The model was trained on VOC2012, a set of 17,000 images. Therefore, we chose not to augment any data. 
Our final training run was training on 17,000 images of the VOC2012 data set.
[hier moet nog wat info ;)]

#### Evaluating on CityScapes

<p style="display:block; margin-left: auto; margin-right: auto;">
  <img src="https://i.imgur.com/eSx9W3d.png" width="200" />
  <img src="https://i.imgur.com/hGiWtwQ.png" width="200" /> 
  <img src="https://i.imgur.com/n92d8n6.png" width="200" />
  <img src="https://i.imgur.com/7eLdi3g.png" width="200" />
</p>

### Evaluating on BSDS300

<p style="display:block; margin-left: auto; margin-right: auto;">
  <img src="https://i.imgur.com/sefPZLE.png" width="200" />
  <img src="https://i.imgur.com/zq57x7c.png" width="200" /> 
  <img src="https://i.imgur.com/fKFauVv.png" width="200" />
  <img src="https://i.imgur.com/spZ7quk.png" width="200" />
</p>

### Evaluating on wheat

<p style="display:block; margin-left: auto; margin-right: auto;">
  <img src="https://i.imgur.com/WbvSQSS.png" width="200" />
  <img src="https://i.imgur.com/ehuJdF0.png" width="200" /> 
  <img src="https://i.imgur.com/DaSeXL2.png" width="200" />
  <img src="https://i.imgur.com/4hp5GwJ.png" width="200" />
</p>


### Combining Both Ablations to Aim for High Scoring Benchmarks
[todo: metric evaluation and compare some well-performing experiments]