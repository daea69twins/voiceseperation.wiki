### Open-source data set of single speaker audio
* [VoxCeleb1 Dataset](https://www.robots.ox.ac.uk/~vgg/data/voxceleb/vox1.html)
* 100,000 utterances for 1,251 celebrities
* 1,251 potential profiles
* each celebrity profile has clips of various interviews split into clips of varying lengths to cut out any other speaker or cut out when there was no audio

#### Filtering out profiles with too few audio clips
* [Jupyter Notebook](https://github.com/daea69twins/voiceseperation/blob/main/ML_data_preparation/merge_30_min_and%20_higher.ipynb)
* Saved and merged audio clips with profiles that had over 30 minutes worth of audio

#### Splitting wav files into clip arrays
* [Jupyter Notebook](https://github.com/daea69twins/voiceseperation/blob/main/ML_data_preparation/waves_to_clip_arrays.ipynb)
* Standardize the clip size

#### Turn clip arrays into training data
* [Jupyter Notebook](https://github.com/daea69twins/voiceseperation/blob/main/ML_data_preparation/clip_arrays_to_training_data.ipynb)


### Custom Dataset for Torch models