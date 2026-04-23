# Deep Video Steganography: Hiding Videos in Plain Sight

A deep learning-based steganography system for hiding secret videos inside cover videos using convolutional neural networks. This project implements the concepts from the paper "Hiding images in plain sight: Deep steganography" extended to video data, with additional security features like block shuffling and video enhancement techniques.

## Project Overview

This project uses deep neural networks to:
- **Hide** a secret video inside a cover video
- **Reveal** the secret video from the container video
- **Enhance** the quality of revealed videos using denoising and sharpening

The system consists of two neural networks trained simultaneously:
1. **Hide Network**: Encodes the secret video into the cover video
2. **Reveal Network**: Decodes the secret video from the container video

## How It Works

### Architecture

The model uses an autoencoder-based architecture with three main components:

1. **Prepare Network**: Transforms the secret image pixels into compressed features suitable for encoding
2. **Hide Network**: Combines the prepared secret features with the cover image to generate the container image
3. **Reveal Network**: Extracts and reconstructs the secret image from the container image

**Basic Working Model:**
![Basic Working Model](steganography/results/base.gif)

**Steganographic Architecture Diagram:**
![Steganographic Architecture](steganography/results/steg_arch.png)

**Full Model Architecture (Combined Hide and Reveal Networks):**
![Full Model Architecture](steganography/results/model_double.png)

**Hide Network Architecture:**
![Hide Network](steganography/results/hide.png)

**Reveal Network Architecture:**
![Reveal Network](steganography/results/reveal.png)

### Training Process

- Both networks are trained simultaneously as a single model
- Uses weighted L2 loss function: `L(c, c', s, s') = ||c - c'|| + β||s - s'||`
- Where `c` and `s` are cover and secret images, and `β` is the weight for secret reconstruction
- Gaussian noise is added during training to prevent LSB (least significant bit) encoding
- Trained on ImageNet dataset (50,000 training images, 7,498 validation images)

### Block Shuffling (Optional Security Feature)

For additional security, the secret video can be encrypted using block shuffling:
- Image is divided into 56x56 pixel blocks
- Blocks are permuted according to a secret key mapping
- The receiver must use the same key to reverse the shuffling after revelation
- This adds an encryption layer on top of steganography

### Video Enhancement

The revealed secret video can be enhanced using:
- **Non-local Means Denoising**: Reduces noise while preserving edges
- **Detail Enhancement (Sharpening)**: Improves image clarity and sharpness

## Project Structure

```
pdp/
├── steganography/              # Main implementation directory
│   ├── train.py               # Training script for the model
│   ├── split_model.py         # Split trained model into hide/reveal networks
│   ├── image_hide.py          # Hide secret image in cover image
│   ├── image_reveal.py        # Reveal secret image from container image
│   ├── video_hide.py          # Hide secret video in cover video
│   ├── video_reveal.py        # Reveal secret video from container video
│   ├── enhance.py             # Enhance revealed video quality
│   ├── test.py                # Test the model on sample images
│   ├── eval.py                # Evaluate model performance
│   ├── hide.keras             # Hide network model
│   ├── reveal.keras           # Reveal network model
│   ├── models/                # Model architecture diagrams
│   │   ├── hide.h5            # Hide model (HDF5 format)
│   │   ├── hide.png           # Hide network diagram
│   │   ├── reveal.h5          # Reveal model (HDF5 format)
│   │   └── reveal.png         # Reveal network diagram
│   ├── checkpoints/           # Training checkpoints
│   ├── dataset/               # Training/validation data
│   │   ├── train_data/        # Training images
│   │   ├── val_data/          # Validation images
│   │   └── eval_data/         # Evaluation images
│   ├── results/               # Output videos and images
│   │   ├── input.png          # Sample input images
│   │   └── output.png         # Sample output images
│   ├── videos/                # Input videos for testing
│   │   ├── secret.mp4         # Secret video sample
│   │   ├── cover.mp4          # Cover video sample
│   │   ├── secret_input.gif   # Secret input animation
│   │   ├── cover_input.gif    # Cover input animation
│   │   ├── secret_outvid.gif  # Secret output animation
│   │   └── cover_outvid.gif   # Cover output animation
│   ├── test_images/           # Test image data
│   └── logs/                  # TensorBoard logs
├── .gitignore                 # Git ignore file
├── requirements.txt           # Python dependencies
└── README.md                  # This file
```

## Where Results Are Stored

All output files are stored in the `steganography/results/` directory:

### Video Outputs
- **cover_outvid_1.avi** - Container video (secret hidden inside cover)
- **cover_outvid_1.mp4** - Container video in MP4 format
- **cover_outvid_224.avi** - Container video (224x224 resolution)
- **cover_outvid_300.avi** - Container video (300x300 resolution)
- **cover_outvid_plain.avi** - Container video without shuffle
- **cover_outvid_reversed.avi** - Container video reversed
- **cover_outvid_shuffle.avi** - Container video with shuffle
- **secret_outvid_1.avi** - Revealed secret video
- **secret_outvid_300.avi** - Revealed secret video (300x300 resolution)
- **secret_outvid_300.mp4** - Revealed secret video in MP4 format
- **secret_outvid_plain.avi** - Revealed secret video without shuffle
- **secret_outvid_shuffle.avi** - Revealed secret video with shuffle
- **enhanced_secret_300_sharp.avi** - Sharpened secret video
- **enhanced_secret_300_sharp_denoise.avi** - Denoised and sharpened secret video

### Image Outputs
- **input.png** - Sample input images (secret and cover)
- **output.png** - Sample output images (revealed secret and container)

## Dependencies

- Python 3.x
- TensorFlow (>=2.0)
- Keras (>=2.2.4)
- OpenCV (>=3.0)
- NumPy
- PIL/Pillow
- scikit-image
- imageio
- matplotlib

## Prerequisites

- GPU with CUDA support (recommended for training)
- Download training dataset: [ImageNet](https://github.com/dusty-nv/jetson-inference/blob/master/docs/imagenet-training.md#downloading-image-recognition-dataset)
- Download evaluation dataset: [Semantic Dataset](https://www.ntu.edu.sg/home/asjfcai/Benchmark_Website/Semantic%20dataset100.zip)

## Installation

1. Clone the repository
2. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

### Training the Model

First, prepare your dataset:
1. Download ImageNet dataset
2. Resize images to 224x224 RGB
3. Organize into `dataset/train_data/` and `dataset/val_data/`

Train the model:
```bash
cd steganography
python train.py
```

Split the trained model:
```bash
python split_model.py checkpoints/steg_model-XX.keras
```

### Hiding a Secret Video

```bash
cd steganography
python video_hide.py --model hide.keras --secret_video videos/secret.mp4 --cover_video videos/cover.mp4
```

With block shuffling (for added security):
```bash
cd steganography
python video_hide.py --model hide.keras --secret_video videos/secret.mp4 --cover_video videos/cover.mp4 --shuffle
```

### Revealing the Secret Video

```bash
cd steganography
python video_reveal.py --model reveal.keras --container_video results/cover_outvid_1.avi
```

With block shuffling (if used during hiding):
```bash
cd steganography
python video_reveal.py --model reveal.keras --container_video results/cover_outvid_1.avi --shuffle
```

### Enhancing the Revealed Video

```bash
cd steganography
python enhance.py --input_video results/secret_outvid_300.avi --denoise --sharpen
```

### Working with Images

Hide secret image in cover image:
```bash
cd steganography
python image_hide.py --model hide.keras --secret_image test/secret.png --cover_image test/cover.png
```

Reveal secret image from container:
```bash
cd steganography
python image_reveal.py --model reveal.keras --container_image test/container.png
```

## Key Features

- **Deep Learning Based**: Uses CNNs for optimal hiding and revealing
- **Video Support**: Extends image steganography to video data
- **Block Shuffling**: Optional encryption for enhanced security
- **Video Enhancement**: Improves quality of revealed videos
- **Batch Processing**: Processes videos in batches for efficiency
- **Progress Tracking**: Real-time progress indicators during processing

## Performance Metrics

- **Training MSE**: ~0.03
- **Test MSE**: ~0.02
- **Training Time**: ~1 week on GTX 1060 (6GB) with batch size 6
- **Input Resolution**: 224x224 pixels
- **Output Resolution**: 300x300 pixels (configurable)

## Training Details

The model is trained for 100 epochs with a batch size of 8 using the Adam optimizer. Training takes approximately 1 week on a GTX 1060 (6GB) GPU with batch size 6. The loss function is a weighted L2 loss:

`L(c, c', s, s') = ||c - c'|| + β||s - s'||`

Where `c` and `s` are cover and secret images respectively, and `β` is the weight for secret reconstruction (set to 0.75).

**Training Graph:**
![Training Graph](steganography/results/train_graph.png)

**Training Loss Graph:**
![Training Loss Graph](steganography/results/losses.png)

## Demo Results

### Image Results

Sample results demonstrate the model's ability to hide and reveal images:

**Input Images (Secret and Cover):**
- **Inputs**: Secret image and Cover image (both 224x224 RGB)

![Input Images](steganography/results/input.png)

**Output Images (Container and Revealed Secret):**
- **Outputs**: Container image (cover with hidden secret) and Revealed secret image

![Output Images](steganography/results/output.png)

- The revealed secret image closely matches the original with minimal loss
- **Training MSE**: 0.03, **Test MSE**: 0.02

### Video Results

The system extends to video data by processing frames sequentially:

**Input Videos (Secret and Cover):**
- **Inputs**: Secret video and Cover video

![Secret Input](steganography/results/secret_input.gif) ![Cover Input](steganography/results/cover_input.gif)

**Output Videos (Container and Revealed Secret):**
- **Outputs**: Container video (cover with hidden secret) and Revealed secret video

![Secret Output](steganography/results/secret_outvid.gif) ![Cover Output](steganography/results/cover_outvid.gif)

- Videos are processed in batches of 4 frames for efficiency
- Output videos can be enhanced using denoising and sharpening techniques

## Important Notes

- Use lossless video formats (AVI with MJPG codec) to preserve hidden data
- Both sender and receiver must share the same shuffle key if using block shuffling
- The model requires RGB images/videos at 224x224 resolution
- Pre-trained models may need retraining for Python 3 compatibility

## Security Considerations

- Block shuffling adds an encryption layer (optional)
- The hidden data is distributed across the cover video
- Without the reveal model and shuffle key, extraction is extremely difficult
- Gaussian noise during training prevents simple LSB attacks

## Tips and Tricks

- **Custom Generator**: The model uses a custom generator to feed input images and labels from the dataset directory. In this autoencoder approach, input images are fed from the same directory with different seed values. The output labels are the corresponding input images in each iteration.

- **Custom Loss Function**: To implement custom loss, calculate hide and reveal loss separately and add them using custom loss weights. Pass these loss functions as custom objects for prediction at runtime.

- **Model Splitting**: After training, split the model into hide and reveal networks. Separate the encoder (initial block) from the parent model by specifying the required intermediate layer as its final output. For the decoder part, create a new input layer and connect it to the lower layers by re-initializing them with the same name and reloading corresponding weights.

- **Lossless Formats**: The model supports only lossless formats. Ensure the output container image is not modified before decoding. Save container videos using uncompressed (lossless) codecs like Huffman HFYU or Lagarith LAGS.

- **Block Shuffling**: Use permutation-based block shuffling for encrypting input secret images. Divide the image into blocks of fixed size (56x56) and permute them according to a predefined sequence (shared secret key) before hiding. The receiver decodes the secret image using this secret key.

- **Training Monitoring**: To monitor training progress and visualize images during training, implement a custom TensorBoard image logger since Keras doesn't have a built-in image logger.

- **Learning Rate Decay**: Use learning rate decay and higher batch size (with better GPU) for faster training and convergence.

- **Final Layer Activation**: Don't use "relu" activation on the final layers corresponding to model outputs.

- **Denormalization**: Don't forget to denormalize final output images for viewing if you normalized input images during training.

- **Evaluation Metrics**: Accuracy has little meaning for autoencoder networks since it's essentially a regression task. Use MSE or KL divergence (on unseen data) as metrics to evaluate performance.

## Future Improvements (TODO)

- Change error metric from MSE to SSIM
- Train the model with Lab color space
- Use bigger images for training (513x513)
- Support for lossy image and video formats
- Improve the accuracy and quality of video output
- Support for hiding synthetic images (not natural)
- Make the model resistant to noise and affine transformations
- Try GAN-based adversarial training for improving imperceptibility
- Implement custom technique for hiding pixels across multiple frames using temporal information

## Acknowledgments

- [Hiding images in plain sight: Deep steganography](https://papers.nips.cc/paper/6802-hiding-images-in-plain-sight-deep-steganography)
- [Deep-Steganography GitHub](https://github.com/harveyslash/Deep-Steganography)
- [Towards Data Science - NIPS 2017](https://towardsdatascience.com/nips-2017-google-hiding-images-in-plain-sight-deep-steganography-with-interactive-code-e5efecae11ed)
- [PyImageSearch - Keras Multiple Outputs](https://www.pyimagesearch.com/2018/06/04/keras-multiple-outputs-and-multiple-losses/)
- [Machine Learning Mastery - Keras Functional API](https://machinelearningmastery.com/keras-functional-api-deep-learning/)
- [OpenCV - Non-local Means Denoising](https://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_photo/py_non_local_means/py_non_local_means.html)
