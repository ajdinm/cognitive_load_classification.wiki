Welcome to the cognitive_load_classification wiki! This page will contain all necessary information for working with repository.


### Dependencies
***
For successful execution of the code in this repository, MATLAB Software Suite is needed along with following dependencies:
* Statistics and Machine Learning Toolbox
* Optimization Toolbox
* Signal Processing Toolbox
 
### Workflow
***

### 1 Feature extraction
In order to train and classify data based on input signals, process of feature extraction is to be performed first. This process can be skipped, as we offer [Dummy data](https://github.com/ajdinm/cognitive_load_classification/tree/master/src/DummyData) with necessary features. If you wish to use that data, copy everything onto `src/` and then can skip to 2. Otherwise, follow forthcoming instructions.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1. Begin with the [VCC_timeSegment.m](https://github.com/ajdinm/cognitive_load_classification/blob/master/src/VCC_timeSegment.m) file which was provided to us for the project.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.2. On line 12 you must provide the full path to the directory where raw driving data is 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.3  After you run the script, all time segments from all the raw driving data are collected and saved.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.4. Open the  [FeatureExtraction.m](https://github.com/ajdinm/cognitive_load_classification/blob/master/src/FeatureExtraction.m) script.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.5. On 8 line you must provide the directory of where you have the raw driving data

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.6. On line 9 you must fill out which scenario you want to extract features from. 
Either ‘SW’, ‘HE’ or ‘CR’.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.7. The script needs to be run three times, one for each scenario. Remember to change the scenario at line 9.

