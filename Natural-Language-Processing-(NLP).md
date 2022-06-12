Natural Language Processing is a branch of Machine Learning that uses various approaches and frameworks/libraries to extract meaning and metadata from textual data. You can take inputs of textual data and provide value back to users or systems by extracting entities, classifying the text (sentiment, emotion, relations), identifying keywords, or by providing answers to any questions posed.

# Introductions

## Use Cases

- https://medium.com/nlplanet/two-minutes-nlp-33-important-nlp-tasks-explained-31e2caad2b1b

### Classification

- Text Classification: assigning a category to a sentence or document (e.g. spam filtering).
- Sentiment Analysis: identifying the polarity of a piece of text.
- Fake News Detection: detecting and filtering out texts containing false and misleading information.
- Stance Detection: determining an individual’s reaction to a primary actor’s claim. It is a core part of a set of approaches to fake news assessment.
- Hate Speech Detection: detecting if a piece of text contains hate speech.

### Information Retrieval and Document Ranking

- Sentence/document similarity: determining how similar two texts are.
- Question Answering: the task of answering a question in natural language.

### Text-to-Text Generation

- Machine Translation: translating from one language to another.
- Text Generation: creating text that appears indistinguishable from human-written text.
- Text Summarization: creating a shortened version of several documents that preserves most of their meaning.
- Text Simplification: making a text easier to read and understand, while preserving its main ideas and approximate meaning.
- Lexical Normalization: translating/transforming a non-standard text to a standard register.
- Paraphrase Generation: creating an output sentence that preserves the meaning of input but includes variations in word choice and grammar.

### Knowledge bases, entities and relations

- Relation extraction: extracting semantic relationships from a text. Extracted relationships usually occur between two or more entities and fall into specific semantic categories (e.g. lives in, sister of, etc).
- Relation prediction: identifying a named relation between two named semantic entities.
- Named Entity Recognition: tagging entities in text with their corresponding type, typically in BIO notation.
- Entity Linking: recognizing and disambiguating named entities to a knowledge base (typically Wikidata).

### Topics and Keywords

- Topic Modeling: identifying abstract “topics” underlying a collection of documents.
- Keyword Extraction: identifying the most relevant terms to describe the subject of a document

### Chatbots

- Intent Detection: capturing the semantics behind messages from users and assigning them to the correct label.
- Slot Filling: aims to extract the values of certain types of attributes (or slots, such as cities or dates) for a given entity from texts.
- Dialog Management: managing of state and flow of conversations.

###  Text Reasoning

- Common Sense Reasoning: use of “common sense” or world knowledge to make inferences.
- Natural Language Inference: determining whether a “hypothesis” is true (entailment), false (contradiction), or undetermined (neutral) given a “premise”.

### Text-to-Data and Data-to-Text

- Text-to-Speech: technology that reads digital text aloud.
- Speech-to-Text: transcribing speech to text.
- Text-to-Image: generating photo-realistic images which are semantically consistent with the text descriptions.
- Data-to-Text: producing text from non-linguistic input, such as databases of records, spreadsheets, and expert system knowledge bases.

### Text Preprocessing

- Coreference Resolution: clustering mentions in text that refer to the same underlying real-world entities.
- Part Of Speech (POS) tagging: tagging a word in a text with its part of speech. A part of speech is a category of words with similar grammatical properties, such as noun, verb, adjective, adverb, pronoun, preposition, conjunction, etc.
- Word Sense Disambiguation: associating words in context with their most suitable entry in a pre-defined sense inventory (typically WordNet).
- Grammatical Error Correction: correcting different kinds of errors in text such as spelling, punctuation, grammatical, and word choice errors.
- Feature Extraction: extraction of generic numerical features from text, usually embeddings.

## Transformers

- https://github.com/huggingface/transformers
- https://medium.com/nlplanet/two-minutes-nlp-20-learning-resources-for-transformers-1bbff88b7524
- https://jalammar.github.io/illustrated-transformer/

## Models

- https://gcmori.medium.com/what-are-the-top-nlp-language-models-71e4d780f5a0

- [BERT - BERT (Bidirectional Encoder¹ Representations from Transformers)](https://huggingface.co/blog/bert-101)
- [RoBERTa (Robustly Optimized BERT Pre-Training Approach)](https://medium.com/dataseries/roberta-robustly-optimized-bert-pretraining-approach-d033464bd946)
- [CodeBERT](https://github.com/microsoft/CodeBERT)
- [ALBERT](https://huggingface.co/docs/transformers/model_doc/albert)
- [OpenAI's GPT-3](https://en.wikipedia.org/wiki/GPT-3)
- [MUM - Multitask Unified Model](https://medium.com/geekculture/mum-how-new-googles-algorithm-will-change-nlp-3daebf47b85d)

## Languages/Hosting

### Node

- https://developer.ibm.com/tutorials/environments-for-running-ai-in-nodejs/

### Python

#### pytorch

- https://pytorch.org/tutorials/intermediate/flask_rest_api_tutorial.html
- https://pytorch.org/get-started/cloud-partners/

#### tensorflow

- https://www.tensorflow.org/tfx/serving/serving_basic
- https://www.geeksforgeeks.org/python-model-deployment-using-tensorflow-serving/
- https://levelup.gitconnected.com/using-tensorflow-with-flask-and-react-ba52babe4bb5

## Solutions (frameworks/libraries)

### PyTorch vs Tensorflow

- https://www.assemblyai.com/blog/pytorch-vs-tensorflow-in-2022/
- https://medium.com/@alessandromondin/pytorch-vs-tensorflow-data-structures-comparison-in-a-classification-task-f06bb21f9406
- https://news.ycombinator.com/item?id=29552665

### PyTorch 

- https://pytorch.org/
- https://github.com/spinningideas/resources/wiki/PyTorch

#### Code

- https://github.com/arition/torch-js

#### Tutorials/Examples

- https://blog.natml.ai/running-pytorch-models-in-nodejs-3bce7b709891

### Tensorflow

- https://www.tensorflow.org/
- https://github.com/spinningideas/resources/wiki/Tensor-Flow

#### Code

- https://github.com/tensorflow
- https://github.com/tensorflow/tfjs

#### Tutorials/Examples

- https://www.tensorflow.org/lite/examples/bert_qa/overview
- https://www.tensorflow.org/lite/tutorials/model_maker_question_answer
- https://github.com/tensorflow/tfjs-models
- https://medium.com/android-news/tensorflow-serving-with-firebase-44146e2528eb

### AWS SageMaker

- https://aws.amazon.com/pm/sagemaker/

#### Tutorials/Examples

- https://aws.amazon.com/blogs/machine-learning/distributed-fine-tuning-of-a-bert-large-model-for-a-question-answering-task-using-hugging-face-transformers-on-amazon-sagemaker/

### IBM Watson

- https://github.com/watson-developer-cloud
- https://www.ibm.com/cloud/watson-natural-language-understanding

#### Tutorials/Examples

- https://github.com/watson-developer-cloud/natural-language-understanding-nodejs

### Compromise

- https://github.com/spencermountain/compromise

#### Tutorials/Examples

- https://github.com/CharlesDLandau/chatter_nlp

### txtai

- https://neuml.github.io/txtai/
- https://github.com/neuml/txtai
- https://towardsdatascience.com/introducing-txtai-an-ai-powered-search-engine-built-on-transformers-37674be252ec

