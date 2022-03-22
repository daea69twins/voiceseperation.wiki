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
* pipwin
* instead of pip for pyaudio, use 'pipwin install pyaudio'
* audioplayer
### Directory Changes
* change file to the name you would like for the audio recording
* if you want the audio file in the same directory as the python code keep the directory as './'
### Audio Recording
* This code will record audio using the microphone that is utilized by the computer running it
* Make sure a microphone is connected and working
* This audio should have two people speaking
## Running the Code
* Make sure to change the file and filepath directories
* From the command line in the directory with the python program enter the command 'python mock01_wrapper.py'
* Once started, the program will record audio for 15 seconds with prompts alerting you when it has started and stopped
* When the wrapper has finished splitting the audio, each stream will play back one at a time before the program exits
* This recording along with the two streams produced will be in the directory you provided to listen back to