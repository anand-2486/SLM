# Building a 15M parameter Small Language Model from Scratch
We will use a dataset specificially meant for 3-4 year old kids, it will help us reduce the size of our language model.

Our main aim is to make model in such a way that it understand Structure/Forms of English and Meaning of the stories also.

- Dataset is available in HF in name of tiny stories

## Part-1 Creating dataset
- Install the required libraries/requirements.
- import the required dataset from the Hugging face platform using dataset library
- When the dataset is imported completely we are ready to go for pre-processing.
- data is been divided into training and validation split

## Part-2 Pre-Processing
- dataset consist of training and validation data
- it is one of the most impartant part while creating an llm
- it has 3 important blocks:- Input, Processor, Output block
- data preprocessing happens within input block
- computer doesnt understand english words, sentence etc so we need to convert sentences in form of numerical format.

- we can do character and word based tokenization but both are not efficient as if we go by those method vocabulary size for the model will become very large which may become complex for model to handle

- we will be following subword based tokenization whose vocabulary will consist of word, letter and subwords everything
- here BPE will be followed which is byte pair encoding which means breaking the dataset into token which can be subwords, words, characters

### What we need to do?
- we need a dataset which will be given to Tokenizer(in this case it is BPE) which in result will give tokens along with their tokens
- we will be storing all the data in .bin file instead of ram as it will make the code very slow
- from the bin file we will be creating a memory mapped array(memory map will contain all the token ids)
- will be splitting the dataset into multiple batches(batches are been made for faster processing of data)

- tiktoken is an open source tokenizer which consist of multiple models
- tiktoken is a fast tokenizer library developed by OpenAI.
- Preprocessing approach is inspired by Andrej Karpathy's nanoGPT data preparation code.

- main idea is to convert the whole data from text format to numerical format

- we will be creating 2 files train.bin and validation.bin which will store the tokenIDs of whole dataset
- tokenIds are stored on disk rather than RAM for increasing efficiency