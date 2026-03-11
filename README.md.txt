# German to English Translator

This project implements a basic Neural Machine Translation system that translates German sentences into English.

The model is built using a Sequence-to-Sequence (Seq2Seq) LSTM architecture implemented with Keras and TensorFlow.

## Dataset

German-English sentence pairs from the Tatoeba dataset.

Source:
https://www.manythings.org/anki/

## Model Architecture

Embedding Layer  
LSTM Encoder  
RepeatVector  
LSTM Decoder  
Dense Softmax Output Layer  

## Technologies Used

Python  
Keras  
TensorFlow  
NumPy  
Pandas  
Matplotlib  

## How to Run

1. Install dependencies

pip install -r requirements.txt

2. Run the notebook

German_to_English_Translator.ipynb