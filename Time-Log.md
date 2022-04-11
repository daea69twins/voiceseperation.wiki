Alex Brown: 
* 2/8, 12-4
* 2/10, 930-11, 1230-5
* 2/14, 6:30-8
* 2/15, 11-4:10
* 2/16, 4-7
* 2/17, 2-5
* 2/21, 6-9
* 2/26, 4-5
* 2/28, 6:30-8
* 3/1, 1:50-2:50
* 3/2, 9-12:30 working on asteroid library setup and cuda setup; 2:30-4:30 research into dataset metadata and custom training for convtasnet model
* 3/3, 3-5 working on picking open source resources for our wrapper; organizing plan for rest of semester
* 3/4, 2:30-4:30 met with Evie to work on initial wrapper implementation
* 3/7, 12:30-2:30 worked on inherited dataset class based on asteroid implementation
* 3/7, 6:30-9:30 struggling with dimensional errors to make the dataset class work with the PyTorch training
* 3/8, 2:00-4:15 finally got the pytorch trainer to accept my inherited dataset object. still struggling with system resources issues
* 3/10, 2:45-5:00 check in meeting with sponsor, working to implement the wrapper on the embedded dev board
* 3/21, 6:30-8:30 working to resolve memory allocation issues; my pc doesn't seem capable of training
* 3/22, 10:00-4:00 working to resolve hardware struggles; fixed CUDNN dependency errors and PyTorch now recognizes my NVIDIA 1050Ti GPU; still struggling
  to get the test trainer to run, citing errors about page file being too small
* 3/24, 2:30-5:00 working to resolve CUDNN errors; perhaps my PC just can't handle the data; starting porting code to Google Colab to see if we can 
  train there
* 3/26, 1:00-3:00 investigating the way to create our data preparation suite; should we have full random access to source clips?? seems too much overhead
* 3/27, 1:00-5:00 working on data preparation suite; "shattering" our largest character data files so that we have thousands of training clips
* 3/28, 6:30-8:30 meeting with team, worked with Evie to start combing preparing the new dataset; this one has wayyy more characters to use as noise
* 3/29, 1:00-4:00 working on the script to take a large amount of character (clean) clips, and the noisepool Evie is building, and create a tailored, 
  randomized dataset with a metadata .csv file map that will work with the overloaded DataLoader class i wrote previously
* 3/30, 11:00-12:00am, finished the script mentioned above
* 4/3, 12:00-6:30, worked with Evie on training a trial model using a free virtual machine through Google Colab; this used our custom dataset and 
  DataLoader; although we were able to train the model, which is an improvement on our local machine, we ran into resource issues where GColab restricted 
  GPU use after the first training epoch
* 4/5, 2:00-4:00, team meeting and weekly check-off with Tessa; discussed test plan and final documentation; discussed upgrading our GColab to a premium 
  membership to gain access to improved system resources; JR declined to sponsor the upgrade package, paid for ourselves
* 4/5, 6:45-9:00, met with Evie to work on GColab notebook; with the upgraded system resources we saw extreme improvements in training speed; went from 
  216 minutes for a single training epoch to 58, which is 3.72x faster; initial voice separation results were mediocre, but for only one epoch we were
  impressed 
* 4/6, 1:30-2:20, worked on debugging opening an Asteroid checkpoint from file
* 4/6, 9:30-10:30, worked with Evie to load our trial model from checkpoint and continue training from 20 to 40 epochs
* 4/7, 2:00-5:00, worked as a team to write and prepare our draft for the final documentation paper
* 4/7, 9:30-10:30, worked with Evie to load our trial model from checkpoint and continue training from 40 to 50 epochs
* 4/8, 10:00-11:30, recorded 1.5 hours of me speaking so we can create an audio profile for me
* 4/9, 11:00-1:00, worked with Evie to prepare my audio profile and try to tweak the ConvTasNet training configurations
* 4/11, 1:30-2:30, 4:00-5:00, worked to solve why our Colab training is failing suddenly; was able to search through version control to find a working 
  notebook
* 4/11, 6:30-8:00, normal meeting, worked with Farfan to start preparing the rPi, worked with Evie to start training the model on my audio

Evie Holyoake:
* 2/8, 12-30-4:30
* 2/10, 2-5
* 2/14, 6:30-8
* 2/15, 11-4:10
* 2/16, 4-7
* 2/17, 3-5
* 2/21, 6:30-8
* 2/22, 2-4:00
* 2/24, 3-5
* 2/28, 6-8
* 3/1, 2-4
* 3/2, 2:30-4:30
* 3/3, 3-5 working on picking open source resources for our wrapper; organizing plan for rest of semester
* 3/4, 2:30-4:30
* 3/5, 11:30-12:30 working on updating the wiki
* 3/6, 3-4 updating the wiki
* 3/7, 6:30-8
* 3/8, 2-4
* 3/10 3-5
* 3/21 10:30-11:20 creating demos for NR and Wrapper, 6:30-8
* 3/22 12-1:30 finalizing demo for NR and Wrapper, 2-4
* 3/24 3-5
* 3/28 6:30-8
* 3/29 10:30-12:30 working on getting then noise pool created from vox2 m4a database due to hardware failure deleting the vox1 wav dataset
* 3/30 1-5:30 completed the noise pool, working on google colab integration and processing the noise pool into a training dataset
* 3/31 10:30-12:30, 3-5 ran noise pool through the training data creation script and uploaded it to google drive
* 4/3 12:00-6:30, training model on google colab with custom data loader, ran into issue where colab restricted GPU use after the first model
* 4/4 6:30-7 Bi-weekly report
* 4/5 2-4, 6:45-9 working on the final documentation first draft, training the custom model in google colab


Alex Farfan: 
* 2/8 2-4
* 2/10 3-5
* 2/14 5:30-8
* 2/15 2-4
* 2/17 3-5
* 2/21 5:30-8
* 2/22  2-4
* 2/24 3-5
* 2/28 6:30-8
* 3/1 2-4
* 3/3 3-5
* 3/7- 6:30 -8
* 3/8 2:00- 4
* 3/10 3:00-5
* 3/21 6:30-8 Was able to run code on google coral board to record audio and store as .wav file
* 3/22 2:00-4 Interfaced with google coral board to try and get all necessary libraries installed
* 3/24 3:00-5 Continued to interface with google coral board to try and get necessary libraries installed
* 3/28 6:30-8 Switched to the raspberry Pi bc of issues with coral board
* 3/30 3:30-5:30 Continue to try and get a microphone working and recording audio from raspberry pi


Daniel Payan: 
* 2/8 2-4
* 2/10 3-5
* 2/14 5:30-8
* 2/15 2-4
* 2/17 3-5
* 2/21 5:30-8
* 2/22  2-4
* 2/24 3-5
* 2/28 6:30-8
* 3/1 2-4
* 3/3 3-5
* 3/7 6:30 -8
* 3/8 2:00- 4
* 3/10 3:00-5
* 3/21 6:30-8
* 3/22 2:00-4
* 3/24 3:00-5
* 3/28 6:30-8
* 3/30 3:30-5:30