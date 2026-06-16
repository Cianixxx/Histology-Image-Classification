Histology Image Classification (AN2DL - Second Challenge)

This repository contains the codebase for the Second Challenge of the Artificial Neural Networks and Deep Learning (AN2DL) course at Politecnico di Milano. The project focuses on the supervised classification of tissue images across four different classes, each corresponding to a molecular subtype identifying potential diseases.  

> 📄 **Full Report:** For a more in-depth analysis of the data pipeline, the mathematical formulations, and the evaluation metrics, please refer to the [Full Project Report](./AN2DL_Challenges_report2.pdf).
> 
👥 Team

    Daniele Spini   

    Simone Delbuono   

    Giovanni Fiumalbi   

    Luoxi Massimo Yu   

🎯 Objective

The main goal of this project is to correctly classify histology images into four molecular subtypes. Due to the complexity of the dataset and the nature of the task, model performance is evaluated and optimized primarily using the macro F1-score.  
📊 Dataset & Main Challenges

The dataset consists of image/mask pairs:

    Train set: 691 image/mask pairs alongside their ground-truth labels.  

    Test set: 477 image/mask pairs.  

Each mask identifies the regions most likely to contain diseased tissue, which often represents only a small portion of the total image area (5-30%).  

Key Challenges:

    Noisy Data: The training set contained images that did not represent tissues or were corrupted with visual artefacts like green stains.  

    Class Imbalance: The dataset exhibited an uneven distribution among the four classes.  

    Feature Extraction: Extracting meaningful, non-misleading information from a limited and partially inconsistent dataset.  

🛠️ Pipeline and Methodology

Our methodology was split into two sequential stages to ensure robust learning:
1. Dataset Cleaning via Outlier Detection

To mitigate label noise and visual artefacts, we built a feature-based outlier detection pipeline:  

    Feature Extraction: An ImageNet-pretrained EfficientNet-B0 (without the final classification layer) extracted a fixed-length 1280-dimensional embedding for each image.  

    Filtering: An Isolation Forest algorithm was applied to these embeddings to detect and discard outliers.  

    The mathematically defined cleaned dataset is: Dclean​={(xi​,yi​)∣Isolation Forest(ϕ(xi​))=1}.  

2. Supervised Learning & Architecture

The cleaned dataset was used to train a deep convolutional classifier via transfer learning.  

    Architecture: The final chosen architecture was a dual-branch model combining an EfficientNetV2-S backbone (with an increased input resolution of 320×320) and a lightweight mask encoder, fusing both feature streams in a dedicated head. Class probabilities were computed via a softmax function: y^​=softmax(Wx+b).  

    Loss Function: To handle class imbalance, the network minimized a class-weighted cross-entropy loss: L=−N1​∑i=1N​wyi​​yi​log(y^​i​).  

    Training Strategy: Optimization followed a two-stage approach: initially freezing the backbone to train only the classification head, then unfreezing selected backbone layers for fine-tuning with a lower learning rate.  

3. Regularization & Augmentation

To further improve robustness, we employed:  

    Histology-oriented data augmentation.   

    MixUp and CutMix regularization.   

    Pseudo-labeling with high-confidence predictions.   

🏆 Results & Key Findings

    Performance Gain: The pipeline achieved a consistent macro F1-score improvement compared to the baseline, climbing from 0.2547 (baseline) up to 0.3730 thanks to data augmentation, MixUp, and pseudo-labeling.  

    Resolution Matters: Increasing the input resolution to 320×320 yielded a clear improvement, highlighting the importance of fine-grained histological details.  

    Failed Experiments: Replacing the Adam/AdamW optimizer with Lion or freezing Batch Normalization layers resulted in a performance decrease. Additionally, GAN-generated samples did not improve validation performance.  

    Limitations: Despite achieving the best results with the EfficientNetV2-S architecture, generalization remained limited and overfitting persisted, mainly due to the small size and quality of the raw data.
