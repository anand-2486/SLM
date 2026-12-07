# Building a 15M parameter Small Language Model from Scratch
We will use a dataset specificially meant for 3-4 year old kids, it will help us reduce the size of our language model.

Our main aim is to make model in such a way that it understand Structure/Forms of English and Meaning of the stories also.

- Dataset is available in HF in name of tiny stories

## Part-1 Creating dataset
- Install the required libraries/requirements.
- import the required dataset from the Hugging face platform using dataset library
- When the dataset is imported completely we are ready to go for pre-processing.
- data is been divided into training and validation split