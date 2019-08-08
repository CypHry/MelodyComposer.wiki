> ##### WORK IN PROGRESS

## Purpose

The purpose of this page is to create high-level design of the whole project. 

## Project design 

The project has straightforward structure. First the input data has to be preprocessed in order to be used as an input to the neural network. Then the modelled NN will be fed with processed data. After the learning sequance some kind of generator and randomizer with NN will be used to create new music content. Last step is changing the representation of generated melodies back to human readable form (notes / abcnotation / midi / all of them).

### Components 

Three main components can be extracted - data preprocessor, neural network (with generator and randomizer) and output processor.

#### Data preprocessor

#### Neural network

#### Output processor

## Questions 
- [ ] What is the form of raw data (before preprocessing)? Is it one big file or lots of one-song files? 
