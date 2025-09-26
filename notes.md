#  O'Reilly Hands-On Large Language Models
By Jay Allammar and Maarten Grootendorst

## Understanding Large Language Models
### An Introduction to Large Language Models
2022, gpt-2 was the first model to write articles like people.  GPT (generative pre-trained transformer).

#### What is Language AI
Language AI refers to tech that aids on processing language.  Includes LLMs but also things that aid LLMs like retrieval systems. Think RAG.

#### A Recent History of Language AI
History, how to represent language for machines.

##### Representing Language as a Bag-of-Words
Started with bag-of-words. Step 1, tokenization, sentences into words (tokens) or sub-words/tokens.  Used to create vocabulary. Count word occurrences of input from vocabulary to create a number representation used as a vector.

input:      my cat is cute
vocabulary: that is a cute dog my cat
vector:     0    1  0 1    0   1  1

Ignore semantic nature or meaning.  No connection between words.

##### Better Representation with Dense Vector Embeddings
word2vec captured meaning in embeddings, vector representations.  Uses neural networks: input layer, hidden layer(s), output layer.  Considers words that often appear next to other words.  When 2 words typically have the same neighbors, they have similar embeddings.  Used to create probabilities of a words likely neighbors.  Allows use to measure semantic similarity between words.

##### Types of Embeddings
Different types of embeddings: word, sentence, ..., etc.  For different levels of abstraction.  Bag-of-words is at a document level.  word2vec captures words only.

Embeddings are used for classification, clustering, semantic search and retrieval-augmented generation (RAG).

##### Encoding and Decoding Context with Attention
word2vec is a static representation of words.  We want embeddings to change for context. RNN (recurrent neural networks) are used to provide context by modeling sequences of words.  RNNs are used to encode and decode.  Encoding represents input (e.g. sentence) and decoding generates an output (e.g. sentence).  One architecture layers RNNs as follows:

input -> encoder -> decoder -> output

This is an autogressive architecture meaning the each output is fed back in as an input.  Inputs are processed sequentially, one at a time.  More specifically, the encoder builds a context embedding which represents the whole input.

input -> encoder -> context embedding -> decoder -> output

This approach is limited for longer inputs as it builds a single embedding to represent the entire input.

The concept of attention allows the model to focus on important parts of the input.  Attention is added to the decoding step which enable the RNN to generate signals for each input relating to potential output.

##### Attention Is All You Need

