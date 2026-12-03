# Smart Recipe Finder

## CSDS 305 – Final Project

### Project Overview

Smart Recipe Finder is a multimodal semantic search engine that allows users to search for recipes using text, images, audio and video.

I developed this project using ImageBind to represent different types of data in the same embedding space. The application uses Pinecone as a vector database and FAISS HNSW as an alternative search method.

### Dataset

I initially created a dataset with five recipes:

- Spanish omelette
- Margherita pizza
- Spaghetti carbonara
- Hamburger
- Paella

Each recipe contains four modalities: text, image, audio and video.

The initial dataset contains 20 original files, divided into 30 chunks. I later added a chocolate cake recipe through the upload interface, increasing the total to 31 embeddings.

### Main Features

- Multimodal semantic search.
- Text chunking with up to 50 words.
- Audio and video segmentation into 15-second chunks.
- ImageBind embeddings with 1024 dimensions.
- Pinecone vector database.
- FAISS HNSW indexing.
- Top-K retrieval using similarity scores.
- Audio transcription using Whisper.
- File upload and automatic vectorization.
- Multimedia result preview.
- Audio and video timestamps.
- Interactive web interface using Gradio.

### Technologies

- Python
- Google Colab
- PyTorch
- ImageBind
- Pinecone
- FAISS
- Whisper
- Gradio
- OpenCV
- FFmpeg
- gTTS
- Pydub

### Repository Structure

- `Smart_Recipe_Finder.ipynb`: Main project notebook.
- `Smart_Recipe_Finder.zip`: Dataset, processed files, embeddings and HNSW index.
- `README.md`: Project documentation.

The ZIP file contains the following folders:

- `data/`: Original multimedia files and uploaded files.
- `processed/`: Processed chunks and metadata.
- `embeddings/`: Generated embeddings and HNSW index.

### How to Run

1. Open the notebook in Google Colab.
2. Select a GPU runtime.
3. Extract the dataset into a folder named `Smart_Recipe_Finder` in Google Drive.
4. Create a Pinecone account and add your API key to Google Colab Secrets using the name `PINECONE_API_KEY`.
5. Follow the notebook sections to install the dependencies, load the models and prepare the indexes.
6. Launch the Gradio application.

A GPU is recommended because of the size of the ImageBind model.

The notebook also contains dataset generation steps. Running these steps again can overwrite the saved embeddings, so keep a backup of the original dataset and indexes.

### Web Application

The application contains three main sections:

- **Search Recipes:** Search using text, images, audio or video.
- **Upload Files:** Add new multimedia files to the database.
- **Database:** View information about the stored vectors.

Users can select Pinecone or HNSW as the search method, choose the result modality and specify the number of results.

### Limitations

The dataset is relatively small and the videos were generated using static images and audio recordings.

Some cross-modal queries perform better than others. I used Whisper to improve searches based on spoken audio.

The Gradio public link is temporary and requires an active Colab session.

### Course

CSDS 305 – Case Western Reserve University

Fall 2026
