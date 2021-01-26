# sEEG experiments
To synchronize recordings between neural data and experiment design, we use [LabStreamingLayer](https://github.com/sccn/labstreaminglayer) as our Backend. LSL also allows us to synchonize other modalities, such as microphone recordings, video recordings and even eyetrackers, as well.

Experiments are usually implemented in python, even though LSL supports a lot of different programming languages. For simple experiments, we often use [tkinter](https://docs.python.org/3/library/tkinter.html) (tutorial [here](https://realpython.com/python-gui-tkinter/)). Check out https://github.com/c-herff/LSL-Experiments for some example experiments. This [script](https://github.com/c-herff/LSL-Experiments/blob/master/receiveMarkers.py) connects to a marker stream and prints them out and is used for debugging. For more complex experiments, we have used Unity in the past.

### Anatomical labeling
To visualize electrodes, we co-register pre-surgical MR (T1-weighted) and post-surgical CT images. This is done using [img_pipe](https://https://github.com/ChangLabUcsf/img_pipe)

Jeremy (former lab-member) wrote a [tutorial](https://github.com/c-herff/LabManual/blob/main/img_pipe_guide.pdf) on how to get it running on google-cloud servers.