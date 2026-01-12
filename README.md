# Image Captioning AI

A Streamlit web app that generates intelligent captions for images using a CNN + Transformer model(From Scratch).

## Features

- Upload your trained tokenizer (.pkl) and model (.pt) files
- Upload images to generate captions
- Adjustable Top-K sampling for caption generation

## How to Run Locally

1. Install dependencies:
   ```
   pip install -r requirements.txt
   ```

2. Run the app:
   ```
   streamlit run app.py
   ```

## Deployment

This app is designed for deployment on Streamlit Cloud. The model files are loaded via user upload, so no large files need to be included in the repository.

To deploy:
1. Push this code to a GitHub repository
2. Go to [share.streamlit.io](https://share.streamlit.io)
3. Connect your GitHub account
4. Select this repository and set the main file to `app.py`

## Usage

1. Upload your tokenizer.pkl file
2. Upload your model.pt file
3. Upload an image
4. Adjust Top-K sampling if needed

5. Click "Generate Caption"
