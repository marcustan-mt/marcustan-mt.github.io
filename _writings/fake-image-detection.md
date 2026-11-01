---
title: "How I Learned to Worry Less about Fake Images Online"
subtitle: "Research paper on detecting AI-generated images using convolutional neural networks"
category: "Blockers & Solutions"
tags: [research, computer-vision, cnn, deepfakes, ai-detection]
order: 17
---

Co-written with: [Lucas Sheldon ](https://www.linkedin.com/in/lucassheldon/),  [Sun Te](https://www.linkedin.com/in/te-suen/),  [Michael Lee](https://www.linkedin.com/in/michaeldlee23/)

Github Repo: [Link](https://github.com/leethologica/cs7643-project/tree/main)

<div class="callout" markdown="1">

<span class="callout-icon">💡</span> **Summary**: AI-generated images continue to improve, becoming increasingly realistic and convincing. These images have been exploited on social media to spread misin-formation, scams, and propaganda. However, despite their advancements, we demonstrate in this paper that such images remain easily detectable by standard convolutional models. We explored the detection of AI generated fake images with common pre-trained CNNs of varying sizes and architectures, and also applied attribution methods to understand why the detection of these models is an easy task. We also explore performance on imbalanced datasets. Our results suggest that AI-generated fake images are easily distinguishable even by relatively shallow models in imbalanced data setting.<br><br>Warning: Long article ahead!

</div>

### **\[1\] Introduction**

In recent years, AI-generated fake images have improved in quality to the point where humans have trouble identifying them \[26\]. These AI image generators can be used to make silly images on demand, but they also have the potential to be used by malicious actors to mislead and misinform. The capability to detect if an image is fake or not is a strong tool to combat misinformation, scams, and propaganda that is already pervasive on internet.

Earlier studies in this area focused on certain patches and textures \[5\] \[27\], and detecting DeepFakes created by GANs \[23\] \[3\] \[6\] \[17\]. With the recent advancements in diffusion models, there has been an increasing amount of research that focuses on identifying Deep-Fakes created by text-to-image diffusion models such as Stable Diffusion and DALL-E 2. Researchers have found that each model leaves unique artifacts, or ”fingerprints” in their outputs. This enables the identification of both the presence of fake images and the source of their creation \[19\].

However, due to the novelty of diffusion models, existing research has not yet explored the comparisons across multiple pre-trained models remain unexplored, as does an analysis of the performance differences between pre-trained models and models trained from scratch (e.g., MobileNet without pre-trained weights versus MobileNet pre-trained on ImageNet). Additionally, the application of weighted cross-entropy loss to assess the impact of training on imbalanced datasets for deepfake identification remain unexplored.

For this paper, we sought to develop models capable of distinguishing AI generated images from real images. Through our exploration we made an unexpected, yet welcome, discovery that AI generated im-ages are, in fact, remarkably distinguishable from real images. We observed in many cases detection accuracy of 99% on balanced datasets. While traditional machine learning techniques such as SVM and KNN approaches can sometimes struggle with this task, neural network approaches oftentimes achieve near perfect distinction between real and fake images across a wide variety of deepfake detection benchmarks\[24\]. Convolutional approaches have been tested against different kinds of generated datasets ranging from generative architectures like CycleGAN to more recent diffusion methods and have consistently demonstrated high performance.

This discovery lead to the heart of our paper: why are AI generated images easy for deep convolutional models to distinguish from real images? What aspects of the images are focused on for detection? When does this performance break down?

This study focused on two datasets, MS COCO 2014\[12\], a large collection of common objects used as a state-of-the-art benchmark for many computer vision tasks, and COCOFake\[4\], a companion dataset of sorts to COCO which consists of artificially generated common objects using state-of-the-art diffusion models. For each of the samples in COCO, five fake images are gen-erated based on captions associated with the real image using Stable Diffusion v1.4 and Stable Diffusion v2.0. Additionally, the dataset was explicitly designed to disable invisible watermarking of outputs to prevent unintended easiness of discrimination. There are 82,783 real images in the training set and a corresponding 413,915 fake training images. Likewise, there are 40,775 real images in the test set and 202,520 fake test images. Importantly, the images of the MS COCO dataset are arbitrary in size, while all images in COCOFake are generated to be 512x512. Depending on the choice of model, the real COCO images are preprocessed to match the size of the model’s input, and will be discussed further in the approach section below.

### **\[2\] Approach**

We initially anticipated that detecting fake images would be challenging due to their complexity, but contrary to our expectations, the model performed better than anticipated. As a result, we wanted to understand the reasons behind the performance and how we could adapt the results to better reflect real-world conditions.

<mark class="hl-yellow" markdown="span">**2.1 Benchmarking Real vs Fake Image Detection with Pre-trained and Non-pre-trained Models**</mark>

To tackle the challenge of detecting fake images, we began by evaluating the performance of various CNN models with pre-trained weights. These models varied in architecture and size, from smaller models like MobileNet \[9\] and SqueezeNet \[11\] to larger models like ResNet101\[7\] and EfficientNet \[22\]. By using these pre-trained models, we were able to establish benchmark accuracy scores for deepfake detection. In addition to using pre-trained models, we trained MobileNet from scratch to evaluate performance without the influence of pre-training on ImageNet weights.

To manage the COCO dataset, we utilized FiftyOne \[25\], a dataset management library. For the deep learning framework, we employed PyTorch along with several of its pre-trained CNN architectures \[16\]. Preprocessing was essential due to the size discrepancy between fake and real images. Fake images were generated at a fixed size of 512 x 512 pixels, while real images varied between 224 and 640 pixels. Consequently, we standardized and preprocessed the datasets through two main steps: (1) resizing images to meet the input requirements of the CNN models, and (2) normalizing the images.

After preprocessing, the images and their corresponding labels were fed into our CNN models using standardized hyperparameters: (1) 25 to 30 epochs, (2) Adam optimizer, (3) Binary Cross-Entropy loss. To utilize the pre-trained CNNs as feature extractors, we replaced the final feed-forward classification head with linear layers and an activation function.

<mark class="hl-yellow" markdown="span">**2.2. Understanding Results from Models**</mark>

To understand our model accuracy scores, we utilized Captum \[14\] and Matplotlib \[10\], along with attribution techniques: Guided Grad-CAM \[18\], Integrated Gradients \[21\], and SHAP \[13\]. These techniques were used to understand what regions of the images where focused on and which regions of the images contributed most to a positive or negative classification. Furthermore, we per-formed statistical analyses on various image properties to uncover potential inherent differences between real and fake images that could explain the observed results.

<mark class="hl-yellow" markdown="span">**2.3. Inducing Imbalanced Dataset**</mark>

Building on these findings, we trained on varying artificially imbalanced datasets that favors more real images.

### \[3\] Experiments and Results

<mark class="hl-gray" markdown="span">**3.1. CNN Models Training and Evaluation**</mark>

We explore the performance of four convolutional neural networks architectures that are widely used for image classification tasks: ResNet, MobileNet, SqueezeNet, and EfficientNet. We train these models using pre-trained weights from ImageNet, leveraging the knowledge encoded in the weights to facilitate faster convergence and improved performance.

ResNet (Residual Network) \[7\] introduces residual connections that bypass one or more layers which allow the network to focus on learning the residual functions rather than full transformation. ResNet-18, with its simpler architecture and fewer parameters and ResNet-50, with its deeper architecture and bottleneck blocks, are trained to evaluate their performance.

SqueezeNet \[11\], a lightweight neural network that achieves AlexNet-level accuracy with 50x fewer parameters, along with EfficientNet \[22\] and MobileNet \[9\], are also trained and evaluated to explore strategies for saving computational resources.

The main hyperparameters for our model training includes optimizer, loss function, learning rate, batch size and the number of epochs. Batch size is chosen to balance the computational efficiency and gradient stability. For certain models, for example EfficientNet and MobileNetV2, the batch size is constrained by the memory limitations of computing resource. As for learning rate, a learning rate of 0.0001 is used for ResNet while other models use 0.001. This is due to the observed training behavior: larger learning rates such as 0.001 caused unstable optimization in ResNet, resulting in wildly fluctuating accuracy and loss curves.

Adam is used as the optimizer for all model without additional tuning due to its widespread robustness across various neural networks and tasks. Cross-Entropy loss is chosen as the loss function because it aligns naturally with the requirements of classification task. See table 1 for the other hyperparameters.

**<u markdown="span">Table 1: </u>**<u markdown="span">Model Training Hyperparameters</u>

<div class="table-wrap">
<table>
  <tr><td>Model</td><td>Learning Rate</td><td>Batch Size</td></tr>
  <tr><td>ResNet101</td><td>0.0001</td><td>64</td></tr>
  <tr><td>ResNet18</td><td>0.0001</td><td>128</td></tr>
  <tr><td>ResNet50</td><td>0.0001</td><td>128</td></tr>
  <tr><td>EfficientNet</td><td>0.001</td><td>16</td></tr>
  <tr><td>SqueezeNet</td><td>0.001</td><td>128</td></tr>
  <tr><td>MobileNetV2</td><td>0.001</td><td>4</td></tr>
</table>
</div>

Table 2 and 3 shows the accuracy and entropy loss, respectively, over epochs of all four CNN models. The result suggests that all models do not show significant overfitting. The training loss steadily decreases while the validation loss remains stable, indicating that the models generalize well on unseen data.

**<u markdown="span">Table 2:</u>**<u markdown="span"> Accuracy Table for pre-trained Models</u>

<div class="table-wrap">
<table>
  <tr><td>Model</td><td>Split</td><td>5 ep</td><td>15 ep</td><td>25 ep</td></tr>
  <tr><td>ResNet18</td><td>Train</td><td>0.993</td><td>0.995</td><td>0.998</td></tr>
  <tr><td>ResNet50</td><td>Train</td><td>0.997</td><td>0.998</td><td>0.999</td></tr>
  <tr><td>ResNet101</td><td>Train</td><td>0.998</td><td>0.999</td><td>0.999</td></tr>
  <tr><td>SqueezeNet</td><td>Train</td><td>0.993</td><td>0.994</td><td>0.994</td></tr>
  <tr><td>EfficientNet</td><td>Train</td><td>1.000</td><td>0.999</td><td>1.000</td></tr>
  <tr><td>MobileNet</td><td>Train</td><td>0.985</td><td>1.000</td><td>1.000</td></tr>
  <tr><td>ResNet18</td><td>Val</td><td>0.987</td><td>0.992</td><td>0.995</td></tr>
  <tr><td>ResNet50</td><td>Val</td><td>0.997</td><td>0.997</td><td>0.998</td></tr>
  <tr><td>ResNet101</td><td>Val</td><td>0.996</td><td>0.996</td><td>0.997</td></tr>
  <tr><td>SqueezeNet</td><td>Val</td><td>0.992</td><td>0.992</td><td>0.993</td></tr>
  <tr><td>EfficientNet</td><td>Val</td><td>0.999</td><td>1.000</td><td>0.999</td></tr>
  <tr><td>MobileNet</td><td>Val</td><td>0.993</td><td>0.998</td><td>0.998</td></tr>
</table>
</div>

**<u markdown="span">Table 3</u>**<u markdown="span">: Loss Table for pre-trained Models</u>

<div class="table-wrap">
<table>
  <tr><td>Model</td><td>Split</td><td>1 ep</td><td>5 ep</td><td>15 ep</td><td>25 ep</td></tr>
  <tr><td>ResNet18</td><td>Train</td><td>0.080</td><td>0.021</td><td>0.012</td><td>0.010</td></tr>
  <tr><td>ResNet50</td><td>Train</td><td>0.034</td><td>0.007</td><td>0.004</td><td>0.003</td></tr>
  <tr><td>ResNet101</td><td>Train</td><td>0.032</td><td>0.008</td><td>0.003</td><td>0.003</td></tr>
  <tr><td>SqueezeNet</td><td>Train</td><td>0.068</td><td>0.010</td><td>0.010</td><td>0.010</td></tr>
  <tr><td>EfficientNet</td><td>Train</td><td>0.019</td><td>0.000</td><td>0.001</td><td>0.000</td></tr>
  <tr><td>MobileNet</td><td>Train</td><td>0.053</td><td>0.005</td><td>0.001</td><td>0.000</td></tr>
  <tr><td>ResNet18</td><td>Val</td><td>0.005</td><td>0.000</td><td>0.008</td><td>0.002</td></tr>
  <tr><td>ResNet50</td><td>Val</td><td>0.025</td><td>0.000</td><td>0.025</td><td>0.000</td></tr>
  <tr><td>ResNet101</td><td>Val</td><td>0.005</td><td>0.003</td><td>0.001</td><td>0.000</td></tr>
  <tr><td>SqueezeNet</td><td>Val</td><td>0.053</td><td>0.015</td><td>0.015</td><td>0.015</td></tr>
  <tr><td>EfficientNet</td><td>Val</td><td>0.003</td><td>0.002</td><td>0.002</td><td>0.004</td></tr>
  <tr><td>MobileNet</td><td>Val</td><td>0.015</td><td>0.003</td><td>0.001</td><td>0.001</td></tr>
</table>
</div>

**3.2 Isolating pre-trained Effects of Imagenet**

Given that our pre-trained models achieved high accuracy on the task in relatively few epochs, we begin to consider reasons behind the performance. One intuitive explanation is the contribution of pre-trained weights. The hypothesis is that pre-trained model’s initial weights, obtained from training on the large-scale dataset ImageNet, significantly enhance the performance of our neural networks by leveraging the features learned from this dataset.

To validate this hypothesis, we attempted to isolate the effects of the ImageNet dataset by training MobileNetV2 model from scratch, initializing with random weights instead of the default pre-trained weights. The training process used the same dataset and hyperparameters as phase one experiment to ensure a fair comparison.

The model trained from scratch achieved comparable accuracy to the pre-trained model. Figure 1 shows that MobileNetV2 initialized without pre-trained weights surprisingly achieved high accuracy within the first few epochs. The performance gap between the MobileNetV2 model trained with and without pre-trained weights also diminishes rapidly, converging within the first 10 epochs.

Thus, we conclude that the pre-trained weights do not have a significant impact on the model’s performance in this task. This observation aligns with the widely acknowledge understanding that the architecture of CNNs plays a far more critical role than the weights.

**<u markdown="span">Figure 1</u>**<u markdown="span">: Loss and accuracy curves for MobileNetV2 initialized without pre-trained weights</u>

![](/assets/img/writings/fake-image-detection/02.png){: width="668"}

**3.3 Attribution & Interpretability**

Given the high accuracy in our models, we wanted to understand the regions and features of the images our detection models are focused on. For this exploration, we use Guided Grad-CAM \[18\], and Integrated Gradients with our ResNet models. We also used SHAP value maps \[13\] with our MobileNetV2 model.

For our exploration of the ResNet models, we look at the three ResNet models we trained above: ResNet18, ResNet50, and ResNet101. We also looked at the attribution of these models at checkpoints saved at different epochs of training.

For Guided Grad-CAM and Integrated Gradients, we sampled 20 images from the validation set and evaluated our performed attribution on these 20 images for each of our models.

Our hypothesis for this exploration was that the fake images have a global “fingerprint” that is distinct from the real images. This notion of fake images having a fingerprint is discussed in \[19\]; however, the authors of that paper use the unique fingerprints to classify images based on the generative model that created them. We can think of these fingerprints to be similar to the adversarial filters we explored in assignment 3; they are not a feature that a human can use to determine if an image is fake or not.

Many of the fake images are hard to distinguish for a human; our team had to rely on what we will call uncanny valley features. These uncanny features are small details like fingers and hands that simply look wrong, subjects with unrealistic proportions, signs with no real words in them, or faces that look squashed or distorted upon closer inspection. These features that are more obvious to humans are mostly shape-based.

On the other hand, our CNN models in general seem to rely more on the texture of images to distinguish between real and fake images. In Figure 2, we can see a prime example of this focus on texture. From a human perspective, the hands in the image on the left don’t have the correct number of fingers, and in the image on the right, the horizon lines are not consistent though the legs of the giraffes and the trees. The machine perspective of these images are on a few edges, but mostly on the global texture of the images.

We further explored how the depth of the model and the number of training epochs affected the focus of the ResNet models. It should be noted that we display the attribution maps for a single image shown in Figure 3, but the trends seen in the attribution maps for this example are present in others; we do not include more examples for the sake of brevity, but we do include the attribution maps for all 20 images in our supplemental materials.

**<u markdown="span">Figure 2:</u>**<u markdown="span"> We show two fake images on the top row and their corresponding Guided Grad-CAM attribution maps below. These maps where produced from the ResNet101 trained for 25 epochs.</u>

![](/assets/img/writings/fake-image-detection/03.png){: width="662"}

**<u markdown="span">Figure 3: </u>**<u markdown="span">Example fake image from the COCOFake dataset.</u>

![](/assets/img/writings/fake-image-detection/04.png){: width="340"}

In Figure 4, we show our three ResNet models’ Guided Grad-CAM attribution maps at three different points during training. The general trend in this example was that the shallower ResNet models were more focused on shape, while the deeper models were more focused on texture. The different focus of deeper models originate from the fact that as convolutional layers are strung together the receptive field of each subsequent convolutional layer is larger than that of the previous layer, so deeper models will have more layers that have access to feature maps that represent features from the entire image.

**<u markdown="span">Figure 4:</u>**<u markdown="span"> Guided Grad-CAM: Here we show the different Guided Grad-CAM attribution maps for ResNet models of increasing depth and increasing number of training epochs. The original image can be seen if Figure </u><u markdown="span">3.</u>

![](/assets/img/writings/fake-image-detection/05.png){: width="590"}

In Figure 5, we show attribution maps from Integrated Gradients combined with a smoothing technique called Noise Tunnel \[2\] \[1\] \[20\] \[8\]. This technique is used to smooth out the attribution maps generated from gradient based methods like Grad-CAM, Saliency Maps, and Integrated Gradients. It does this by adding Gaussian noise to the inputs to the attribution technique and then combining the resulting attribution maps so that the most contributing regions of all the noisy attribution maps create a smooth and clearer final attribution map. With this technique in mind, Figure 5  helps show that for the most part all of the models are focusing on the dark shadows in the fake image. This would suggest that the fingerprinting of the fake image generator is most no-ticeable in image patches that to the human eye appear to be solid. In other examples, we observed the models focusing on patches of clear skies, the sides of buildings. It may also be the case that, these regions represent pixel patches that are simply not how cameras would capture these solid color patches.

**<u markdown="span">Figure 5:</u>**<u markdown="span"> Integrated Gradients: Here we show the Integrated Gradient attribution maps for the ResNet models of increasing size and increasing number of training epochs. The original image can be seen if Figure </u><u markdown="span">3.</u>

![](/assets/img/writings/fake-image-detection/06.png){: width="571"}

To investigate how MobileNetV2 was making its decisions and gain insight into how it could have learned the task so quickly, we use SHAP \[13\]. Unlike the previously discussed gradient-based explainability techniques, SHAP bases its attributions on Shapley values, a prevalent metric used in cooperative game theory\[15\]. Each feature can be thought of as a player in a game, and SHAP aims to determine a payout to each player based on its contribution to the downstream prediction. In this instance, one could consider each pixel (or a patch of pixels using a mask for computational feasibility) as a player in a game to predict if the global image is real or fake. Each patch receives a Shapely value that measures the marginal contribution of those pixels to the prediction. At a high level, these contributions are determined by procedurally randomly replacing features with corresponding feature from other samples in the dataset and averaging the difference in the final prediction based off of those changes. For each class label, features can take positive or negative Shapely values, indicating whether the feature’s values were indicative of positively or negatively correlating with the corresponding class label.

Figures 6a and 6b visualize the SHAP value maps for a real and fake image respectively. The window and color and texture of the person’s elbow seem to contribute most to the prediction shown in figure 6a, while the body of the person in figure 6b does not appear to contribute positively or negatively to either class, instead focusing more on the wall and floor in addition to the target’s face. Their focus on the background rather than the subject of the image might suggest the importance of texture over anything else, which is typically learned by earlier layers within a deep neural network architecture. The simplicity of these concepts might be able to be learned faster than the more semantically complex concepts learned by later layers, resulting in high distinction accuracy in relatively few epochs.

**<u markdown="span">Figure 6: </u>**<u markdown="span">The SHAP values suggest that the model cares more about texture rather than shape when performing inference. Red indicates positive feature importance while blue indicates negative feature importance to the corresponding classification.</u>

![](/assets/img/writings/fake-image-detection/07.png){: width="583"}

**3.4 Unbalanced Datasets**

Our analysis thus far has indicated that most models are able to distinguish fake images from real ones easily. We hypothesized that this ease of detection could be partially due to using a balanced dataset in our experiments.

**<u markdown="span">Table 4: </u>**<u markdown="span">Accuracy on Artificially Imbalanced Dataset</u>

<div class="table-wrap">
<table>
  <tr><td>Acc.</td><td>2:1</td><td>3:1</td><td>4:1</td><td>8:1</td><td>64:1</td></tr>
  <tr><td>Train</td><td>0.998</td><td>0.997</td><td>0.996</td><td>0.994</td><td>0.999</td></tr>
  <tr><td>Val</td><td>0.988</td><td>0.986</td><td>0.984</td><td>0.984</td><td>0.910</td></tr>
</table>
</div>

As shown in table 4, we experimented with various imbalance ratios, ranging from a 2:1 ratio (two real images for every fake image) to a 64:1 ratio.

We maintained the number of training epochs at 25 throughout these experiments. Although the training accuracy remained consistently high regardless of the dataset’s imbalance, validation accuracy, while still strong ( 91.0%), showed some degradation compared to the near-perfect accuracy (99.9%) observed earlier in the pre-trained models. This suggests that the model is be-ginning to struggle with lower number of examples of fake images, and starting to limit its ability to generalize effectively in distinguishing between real and fake images.

Given the artificially induced imbalanced dataset, we also explored whether incorporating a weighted loss in our cross-entropy function could improve model performance. After applying the appropriate weighted loss, we observed a slight improvement, with the model’s scores returning closer to the high performance seen in our pre-trained models.

**3.5. Statistical Analysis on Dataset**

Quantitatively, we performed a statistical analysis of the real and fake images to identify distinguishing characteristics. Our hypothesis was that the images might contain unique ”fingerprints” that make them easier to detect, consistent with findings from related literature. Our analysis confirmed the presence of inherent differences between the two classes, as summarized in the table below.

We examined the images across five key aspects: (1) Mean Intensity — the average pixel intensity; (2) Contrast — the difference between the darkest and brightest pixels; (3) Sharpness — the clarity and detail of edges; (4) Edge Density — the proportion of edge pixels; and (5) LBP Uniformity — the measure of texture based on binary patterns around each pixel.

The results, as shown in table 5, indicate that real images are significantly clearer than fake images, making them easier to identify.

**<u markdown="span">Table 5:</u>**<u markdown="span"> Statistics on Real vs Fake Image</u>

<div class="table-wrap">
<table>
  <tr><td>Metric</td><td>Real Img.</td><td>Fake Img.</td><td>Stat Sig.</td></tr>
  <tr><td>Mean Intensity</td><td>0.303</td><td>0.298</td><td>Yes</td></tr>
  <tr><td>Sharpness</td><td>12071</td><td>17936</td><td>Yes</td></tr>
  <tr><td>Edge Density</td><td>0.0897</td><td>0.997</td><td>Yes</td></tr>
  <tr><td>Contrast</td><td>0.079</td><td>0.088</td><td>Yes</td></tr>
  <tr><td>LBP Uniformity</td><td>0.036</td><td>0.031</td><td>Yes</td></tr>
</table>
</div>

Qualitatively, we also reviewed the performance of models from other studies using the same dataset. A survey of relevant literature \[24\] revealed that most CNN-based models achieved accuracy scores above 98%. This consistency further validated that our models were performing as expected, reinforcing the reliability of our findings.

### \[4\] Conclusion

In conclusion, we started on this study due to the growing importance of detecting fake images, especially with recent technological advancements that can deceive the human eye. Our findings suggest that while these fake images may fool humans, CNN models are typically effective at distinguishing real from fake images. Even with imbalanced datasets, generated images often exhibit distinct ”fingerprints” that make them detectable. This has significant practical implications—companies that allow users to upload images could leverage models like ours to ensure that fake images are filtered out before being presented to consumers.

Thanks for reading,

😊Marcus

* * *

**References**

- Julius Adebayo, Justin Gilmer, Ian Goodfellow, and Been Kim. Local explanation methods for deep neural networks lack sensitivity to parameter values, 2018.
- Julius Adebayo, Justin Gilmer, Michael Muelly, Ian Goodfellow, Moritz Hardt, and Been Kim. Sanity checks for saliency maps, 2020.
- Darius Afchar, Vincent Nozick, Junichi Yamagishi, and Isao Echizen. Mesonet: a compact facial video forgery detection network. In 2018 IEEE International Workshop on Information Forensics and Security (WIFS), page 1–7. IEEE, Dec. 2018.
- Roberto Amoroso, Davide Morelli, Marcella Cornia, Lorenzo Baraldi, Alberto Del Bimbo, and Rita Cuc-chiara. Parents and children: Distinguishing multimodal deepfakes from natural images, 2024.
- Lucy Chai, David Bau, Ser-Nam Lim, and Phillip Isola. What makes fake images detectable? understanding properties that generalize, 2020.
- Umur Aybars Ciftci, Ilke Demir, and Lijun Yin. Fake-catcher: Detection of synthetic portrait videos using bi-ological signals. IEEE Transactions on Pattern Analysis and Machine Intelligence, page 1–1, 2024.
- Kaiming He, Xiangyu Zhang, Shaoqing Ren, and Jian Sun. Deep residual learning for image recognition, 2015.
- Sara Hooker, Dumitru Erhan, Pieter-Jan Kindermans, and Been Kim. A benchmark for interpretability methods in deep neural networks, 2019.
- Andrew G. Howard, Menglong Zhu, Bo Chen, Dmitry Kalenichenko, Weijun Wang, Tobias Weyand, Marco Andreetto, and Hartwig Adam. Mobilenets: Efficient convolutional neural networks for mobile vision applications, 2017.
- John D. Hunter. Matplotlib: A 2d graphics environment. Computing in Science Engineering, 9(3):90–95, 2007.
- Forrest N. Iandola, Song Han, Matthew W. Moskewicz, Khalid Ashraf, William J. Dally, and Kurt Keutzer. Squeezenet: Alexnet-level accuracy with 50x fewer pa-rameters and &lt;0.5mb model size, 2016.
- Tsung-Yi Lin, Michael Maire, Serge Belongie, Lubomir Bourdev, Ross Girshick, James Hays, Pietro Perona, Deva Ramanan, C. Lawrence Zitnick, and Piotr Dollar´. Microsoft coco: Common objects in context, 2015.
- Scott M. Lundberg and Su-In Lee. A unified approach to interpreting model predictions. CoRR, abs/1705.07874, 2017.
- Scott M. Lundberg and Su-In Lee. Captum: A unified and generic model interpretability library for pytorch, 2020.
- Christoph Molnar. Interpretable Machine Learning. 2 edition, 2022.
- Paszke, S. Gross, F. Massa, A. Lerer, J. Bradbury, G. Chanan, and A. Zhmoginov. Pytorch: An im-perative style, high-performance deep learning library. In Advances in Neural Information Processing Systems (NeurIPS 2019), volume 32, 2019.
- Andreas Rossler,¨ Davide Cozzolino, Luisa Verdoliva, Christian Riess, Justus Thies, and Matthias Nießner. Faceforensics++: Learning to detect manipulated facial images, 2019.
- Ramprasaath R. Selvaraju, Michael Cogswell, Abhishek Das, Ramakrishna Vedantam, Devi Parikh, and Dhruv Batra. Grad-cam: Visual explanations from deep net-works via gradient-based localization. International Journal of Computer Vision, 128(2):336–359, Oct. 2019.
- Zeyang Sha, Zheng Li, Ning Yu, and Yang Zhang. De-fake: Detection and attribution of fake images generated by text-to-image generation models, 2023.
- Daniel Smilkov, Nikhil Thorat, Been Kim, Fernanda Viegas,´ and Martin Wattenberg. Smoothgrad: removing noise by adding noise, 2017.
- Mukund Sundararajan, Ankur Taly, and Qiqi Yan. Axiomatic attribution for deep networks, 2017.
- Mingxing Tan and Quoc V. Le. Efficientnet: Rethinking model scaling for convolutional neural networks, 2019.
- Shahroz Tariq, Sangyup Lee, Hoyoung Kim, Youjin Shin, and Simon S. Woo. Detecting both machine and human created fake face images in the wild. In Proceed-ings of the 2nd International Workshop on Multimedia Privacy and Security, MPS ’18, page 81–87, New York, NY, USA, 2018. Association for Computing Machinery.
- Ruben Tolosana, Ruben´ Vera-Rodr´ıguez, Julian Fierrez,´ Aythami Morales, and Javier Ortega-Garcia. Deepfakes and beyond: A survey of face manipulation and fake detection. CoRR, abs/2001.00179, 2020.
- Vo. Fiftyone: A python library for building and ana-lyzing machine learning datasets, 2020.
- MC Weerawardana and TGI Fernando. Deepfakes detec-tion methods: A literature survey. In 2021 10th Inter-national Conference on Information and Automation for Sustainability (ICIAfS), pages 76–81, 2021.
- Jiachen Yang, Shuai Xiao, Aiyun Li, Guipeng Lan, and Huihui Wang. Detecting fake images by identifying po-tential texture difference. Future Generation Computer Systems, 125:127–135, 2021.
