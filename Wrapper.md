# [Jupyter Notebook](https://github.com/daea69twins/voiceseperation/blob/main/Wrapper/Wrapper%20Demo.ipynb)
## Environment Set-Up
### Anaconda
* Navigator version 2.1.1
* Jupyter Notebook version 6.4.5
* Within the CMD.exe Prompt in the Anaconda Navigator, install the libraries listed below in order
  * this is done with the command 'pip install [libraryname]', for each library separately

### Libraries
* noisreduce
* librosa
* ipython
* matplotlib
* pydub
* soundfile
* torch
* instead of pip use 'conda install -c conda-forge astroid' for this library
* asteroid-filterbanks
* huggingface_hub
* julius
### Directory Changes
* Change filepath to your environment specific path
* Replace the variable 'file' with the name of the file you would like to split with no extension
* Do not put an extension in the file variable, this is necessary so we can alter the split streams output from the model
### Audio Clips
* Audio clips should only be two people speaking
* An example clip can be found [here](https://github.com/daea69twins/voiceseperation/blob/main/Wrapper/week8demo.wav)
## Running the Code
* Make sure to change the file and filepath directories
* Run each cell in order
* From one audio file, 2 files will be produced in the original directory with an _est1.wav and _est2.wav suffix
* Audio playback and graphs for each step will be available within the Jupyter Notebook



# [Python](https://github.com/daea69twins/voiceseperation/blob/main/Wrapper/mock01_wrapper.py)
## Environment Set-Up
This environment is a continuation of the previous environment so make sure to adhere to the above versions and install all of the previous libraries
### Libraries
* 'conda install -c anaconda pyaudio'