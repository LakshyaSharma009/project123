📜 Mahabharath Tiny Language Model
📌 Project Overview

This project implements a character-level Bigram Language Model trained on the Mahabharata corpus using PyTorch. The model learns to generate text by predicting the next character based on the current character.

The goal of this project was to understand:

Tokenization

Embeddings

Language modeling

Neural network training

Text generation

📚 Dataset

Source: Public Mahabharata text corpus

Total length: ~X characters (replace with actual number)

Tokenization: Character-level

🛠️ Tech Stack

Python

PyTorch

Google Colab

🧠 Model Architecture

The model is a Bigram Language Model implemented using:

nn.Embedding(vocab_size, vocab_size)

Each character directly predicts the probability distribution of the next character.

Loss Function:

Cross Entropy Loss

Optimizer:

AdamW

🔁 Training Details

Batch Size: 4

Block Size: 8

Learning Rate: 1e-3

Random Seed: 1337

✨ Text Generation

After training, the model generates new Mahabharata-style text using autoregressive sampling.

Example output:

Dakshamaya sume continuedh)--raises, behold in hropped comen, thegat plain a can of trest of Madraja in the for obs. Com witives agotion a the minist of Takshika and lest them to outh. Satangandi, Arjuprayati answer out of him notable banding the athlum
of these
Samyana.'" I

have the Katyas, I thou
havice cons of
the
slaying it fold a iBhatrowl of ragrace!"-
And Parvata, Vadava
if the Brahma--hands aways, I
non
hacledges the ovenicial of all Vasu indeed him nor of they not insterity, whom and kingda
upons hand been on is bage me. That of the fear of Pratyas I is yalle are
wander, me with the mordes,
howes, I am thou impoised in diparious raistude mrainious a fint waming a like uphols, and like
on the laughing all oftening is a the
virtud. And for began."'" And lidyed its ally agreat is to prowess over laded)
📈 Future Improvements

Upgrade to Transformer architecture

Add multi-head self-attention

Increase context window

Add positional embeddings

Evaluate using perplexity

Train on larger corpus

🎯 Key Learnings

Character-level tokenization

Embedding layers

Language model training

Text generation with neural networks

PyTorch model implementation
