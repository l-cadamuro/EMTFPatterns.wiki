# EMTFPatterns documentation

## General

EMTFPatterns is a set of C++ to compute and store flexibly patterns for the EMTF system.
It is desing to allow an easy replacement of different detector ``superstrip'' geometries and the addition of new detectors in the pattern formation.

The main components of the code are the following:

* **PatternElement**: is the base component of a pattern, and is constituted by a pair of elements [(x,y), (theta,phi), ... whatever]. Is a typedef of a std::pair
* **Pattern**: is an array of PatternElements. Templated on the size of the array.
* **Hit**: is the description of the hit in the EMTF system. Struct of int and floats which directly take their names from the EMTF ntuplizer [here](https://github.com/jiafulow/L1TMuonSimulationsMar2017) but is decoupled in case the code needs to be run on another input.
* **DetectorSegmentationBase**: the way the detector is segmented into ``superstrips'', i.e. regions where we verify for the presence or absence of an LCT. They key function if _getPatternElement_ , which takes as input an hit and, accordingly to the user defined segmentation, outputs a PatternElement.
* **PatternFormerBase**: is the abstract base class that represents a pattern. Its key method is _formPatterns_ , which takes as input a vector of hits and a DetectorSegmentation. It outputs all the possible patterns that can be formed given the hits and the chosen segmentation.

## Typical workflow to define a pattern creator

1. Determine the segmentation needed by creating a derived class of PatternFormerBase that overloads _getPatternElement_ . The class implements the conversion from a LCT hit to a PatternElement , and can do whatever she wants with the hits as long as it produces a pattern element. ThetaPhiSegmentation is an example that splits hits of each sector equally (independently of the subsystem) by their theta and phi values. Both EMTF (local, integers) and real angles (global, floats) coordinates can be configured.
2. Determine the way PatternElements are combined into a different pattern by creating a derived class of PatternFormer that overloads _formPatterns_ .  Typically, different classes will be needed if different patterns are formed (e.g., only CSC pattern, CSC + GEM patterns etc.. they will all need a different PatternFormer). CSCPatternFormer is an example that uses only the CSC information and combines it into a Pattern of 4 elements, one per station.

_makePatterns.cpp_ shows how to run all this.

Note that a valid PatternElement is expected to contain a non-negative integer (i.e., the number that represents the pattern).
Special values are implemented as negative integers and can be
* DetectorSegmentationBase::invalid_pattern_element_  (-888, -888) : the hit is outside the segmentation range
* PatternFormerBase::missing_element_ (-999, -999) : there was no hit at a specific site

