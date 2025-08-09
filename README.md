# Neural Style Transfer and Video Stylization with Super-Resolution Enhancement

## Project Overview

This project implements a deep learning system that applies artistic styles to images and videos using neural style transfer. It leverages pre-trained TensorFlow Hub models for style transfer and enhances output detail using super-resolution (ESRGAN). The system supports HD resolution outputs and efficient video frame-wise processing, including post-processing filters for sharper, polished visuals.

## Features

- Arbitrary style transfer for images and videos.
- Super-resolution enhancement for high-definition results.
- Frame-by-frame video stylization for smooth outputs.
- User prompts for uploading content/style images and videos.
- Post-processing with sharpening and contrast adjustment.
- Saves stylized outputs with timestamped filenames.
- Compatible with local Python environments and Google Colab.

## Project Structure

NeuralStyleTransfer/
│
├── README.md # Project overview, setup, usage, media, and credits
├── requirements.txt # Python package dependencies
├── style_transfer_notebook.ipynb # Jupyter notebook or script for style transfer
├── sample_inputs/ # Sample content/style images and video
│ ├── content.jpg
│ ├── style.jpg
│ └── input_video.mp4
├── sample_outputs/ # Sample stylized results
│ ├── stylized_image.jpg
│ └── stylized_video.mp4

text

## Setup Instructions

1. Clone or download this repository.
2. Install required Python packages using:
pip install -r requirements.txt

text
3. Run the `style_transfer_notebook.ipynb` notebook or your script.
4. Follow prompts to upload content image, style image, and optionally a video.
5. Set output resolution and style intensity as desired.
6. View and download the stylized images and videos from the output folder.

## Usage Notes

- Higher resolution outputs may require more GPU memory and processing time.
- Video stylization is done frame-by-frame; longer videos will take proportionally more time.
- Super-resolution improves quality but adds to the processing steps.
- Sample inputs and outputs are provided for testing and demonstration.

## Author

Aparna Lakshmi  
Email: aparnalakshmi533@gmail.com