# Limb Detection in Behaving Animal Videos

## 1. Description of the setup
The behaving animal (mouse) is running on a wheel. It is illuminated using an infrared light source and imaged using an infrared camera. The animal is unable to see infrared light, which is essential, because visual stimulus may interfere with the experiment. The task of the limb detection algorithm is to identify the positions of the 5 marked spots on the joints of the right front limb of the animal as a function of time. The detection is challenging because of the following reasons

* Infrared camera is grayscale, and while the markings are easily identifiable by eye in most frames, there is not much difference in contrast between the markings and other unrelated objects such as natural coloring of the animal fur.

* When the animal grabs the bar, the markings on the front paw joints come very close together, which makes it hard to tell them apart. In addition, some of the markings may hide behind fingers of the paw, or behind the bar.

In order to amplify the contrast of the markers, glue containing retro-reflective beads is applied as marker. Such markers reflect light back under narrow angle. In conjunction with an orthogonal illumination using a semi-transparent mirror it is now possible to significantly increase the contrast of the markings.


## 2. Previously used solutions
Previously, manual identification of the markings for every time frame were necessary. Software like OCIA and ClickJoint allow user to manually select the markings frame by frame, and save the resulting coordinates to a file. Attempts to automatize the procedure were based on frame-to-frame correlation: the user would specify the location and size of the markings in the initial frame, and the algorithm would try to locate each of the markings in the next frame by shifting the contour of the original markings around within a small distance and correlating the insides with the original. The algorithms break down for the following reasons

Not fail tolerant: If the region is not visible or poorly visible in a given frame, the algorithm will fail to detect it in all the following frames as well.
The marking could randomly have high correlation with something else, for example a spot on the fur or any of the connectors on the wheel. Again, if the algorithm detects it wrong once, it can not continue.


## 3. Currently used solutions
### 3.1 Overview
Currently used approach is a combination of automatic and manual processing, where the user does not have to explicitly specify regions of interest, but has to manually tweak the algorithm parameters to eliminate spurious regions and help algorithm navigate during the situations where the correct regions are not visible. The approach can be subdivided into the following stages

1. Preprocessing
2. ROI automatic identification
3. Time-connecting ROI into traces
4. Time-connecting traces
5. Filtering

### 3.2 Preprocessing
Thanks to the enhanced visibility of retro-reflective beads, the ROI mostly stand out in terms of contrast. Good results are achieved by
1. Applying a background subtraction routine
2. Select a narrow contrast range, which is specific to ROI.

Note that this operation needs to be performed only once. This is a very fast procedure, but it relies on the assumption that the background contrast does not change during the trial.

### 3.3 ROI automatic identification
A simple Breath-First-Search algorithm, (BFS, known as as bwconncomp in Matlab) can be used to partition a frame into nonzero connected components – the ROI. Clearly, the naive algorithm generates too many regions. Some fake ROI appear due to noise. Some real regions can split because of temporary loss of reflection in the middle of the region under certain angles, or because of another object getting in the way. The most straightforward approach to address this problem is to

1. Merge regions within certain grace radius, thus considering loosely separated regions as one.
2. Deleting all regions that are too small, thus reducing noise.

This approach is good, but imperfect. Currently, the main problem is fingers: in addition to appearing and disappearing ROI, the ROI can also be so close together they merge in the contrast view. This problem is significant for later trace assembly. It will not be possible to separate the 3 finger ROI’s into distinct trajectories with gaps, because the merged ROI will be randomly connected to one of its predecessors, resulting in intersecting trajectories.

The major advantage of this approach is that it only depends on the current frame, and is therefore fault tolerant to loss of pixels. But this by itself does not really solve the problem, as the individual regions found in each frame still will have to be time-connected

### 3.4 Time-connecting ROI into traces
A recombination algorithm is necessary to combine separated regions together based on the shortest distance. A further algorithm must connect regions disjoint in time according to overlap in their trajectories.

Initially, it is not obvious how are regions connected from frame to frame. At first, connecting regions according to shortest distance makes sense. If there are extra regions unrelated to markings, they will appear and disappear, and may interfere with the above procedure
The extra regions will need to be deleted afterwards. Firstly, delete all regions that are too big or too small to be relevant. Then automatically deleting all regions that only persist in small part of the movie, and then manually deleting entire sequences of persistent regions that are not related to markings.

### 3.5 Time-connecting traces

### 3.6 Filtering
Finally, all remaining traces that connect to nothing or are persistent noise can be filtered by
Deleting all ROI within certain coordinate and size range
Deleting all traces that are too short and have failed to connect to anything

After filtering, the time-connecting traces can be repeated to improve results.



## 4. Future approaches
Clearly, there are exceptions for any simple rule we can devise to identify the spots. Therefore, it is necessary to do a composite criterion, which would include a compromise between several different approaches.

### 4.1 Correlation analysis
One of the original ideas was to correlate regions of nearby frames, and thus deduce the possible future position of the region based on its past position, or vice-versa. While alone this method lacks predictive power, due to ROI changing shape or disappearing altogether, it can be used as an aid. 

### 4.2 Dynamics analysis
Possibly, additional information can be extracted from the difference between next and previous frame, or the acceleration or other metrics. As of now, the frame rate is too slow for this to be a good estimator, because between two frames ROI can move from invisible to completely visible, and move distances significantly larger than the ROI size.


### 4.3 Supervised Learning
A completely different approach can be taken by applying machine learning. A Deep NN can be taught on movies already identified by hand. Ultimately, such algorithm may be able to identify markings without the need for additional contrast enhancement and any user input except visual validation, which would significantly accelerate experiment and analysis.


## 5. Short-term TODO list
### 5.1 Possible experimental improvements

Increase frame rate. Storage space is not a good argument, as movies can be down-sampled after analysis to save space.
Eliminate possible blocks from tail or wheel
Decrease reflection from bars
Ensure there is an exact number of blobs on the fingers. In certain cases, 4 or 5 distinct blobs were observed, mainly due to separation of fingers.

### 5.2 Possible computational improvements

Enable to select sub-regions for different strategies. E.g. select a x-y range where aggressive merge should be used (e.g. shoulder), and another region, where aggressive split should be used (e.g. fingers).
