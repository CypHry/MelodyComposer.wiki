## Purpose

The purpose of this page is to write down the software requirements specification for MC.

## SRS

* [MCSRS01] The only input should be text files (or one big file) with songs written in abc notation.
* [MCSRS02] All the songs used should remain consistent in terms of the music style. 
* [MCSRS03] The parser for music data should be created in order to change the representation from abcnotation to the one used in neural  network (and to midi file?) as well as the other way around. 
* [MCSRS04] The neural network should be able to compose new music content, not seen previously in the training data.