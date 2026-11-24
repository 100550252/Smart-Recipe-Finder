# Smart-Recipe-Finder
Data Preparation

First, I created a small dataset with five different recipes. For each recipe, I included a text file with the ingredients and instructions, a real image, an audio generated from the text, and a video combining the image and audio.

I organized the project into three main folders: data, where I store the original files; processed, where I store the chunks and metadata; and embeddings, where I store the final vectors.

I divided the text into chunks of up to 50 words and the audio and video into segments of 15 seconds. After this process, I obtained 30 chunks from the 20 original files.

##Vectorization

For the vectorization, I decided to use ImageBind, a pretrained model developed by Meta. I chose this model because it allows me to convert different types of data into embeddings within the same vector space.

For text, images and audio, I generated the embeddings directly. For videos, I extracted a central frame and the audio, generated both embeddings separately and calculated their average.

Each embedding contains 1024 numerical values. I also normalized the vectors and assigned a unique ID and metadata to each one, including the recipe name, modality and original file.

##Pinecone

Finally, I created an index in Pinecone and uploaded the 30 embeddings with their metadata. I used cosine similarity to compare the vectors.

The idea is that a user can upload a picture of a dish or describe its ingredients, and the system can retrieve related recipes from the database.

I kept the dataset small because I wanted to test the entire process before working with a larger dataset.
