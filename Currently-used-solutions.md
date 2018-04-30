[[https://github.com/HelmchenLabSoftware/contrast-marker-video-tracker/blob/master/docs/img/gui-main.png|alt=gui-main]]


Currently used approach is a combination of automatic and manual processing, where the user does not have to explicitly specify regions of interest, but has to manually tweak the algorithm parameters to eliminate spurious regions and help algorithm navigate during the situations where the correct regions are not visible. The approach can be subdivided into the following stages

1. [Preprocessing](Currently-used-solutions#1-preprocessing)
2. [ROI automatic identification](Currently-used-solutions#2-roi-automatic-identification)
3. [Time-connecting ROI into traces](Currently-used-solutions#3-time-connecting-roi-into-traces)
4. [Time-connecting traces](Currently-used-solutions#4-time-connecting-traces)
5. [Filtering](Currently-used-solutions#5-filtering)

### 1. Preprocessing

[[https://github.com/HelmchenLabSoftware/contrast-marker-video-tracker/blob/master/docs/img/mouse-run-threshold.png|alt=mouse-run-threshold]]

Thanks to the enhanced visibility of retro-reflective beads, the ROI mostly stand out in terms of contrast. Good results are achieved by
1. Applying a background subtraction routine
2. Select a narrow contrast range, which is specific to ROI.

Note that this operation needs to be performed only once. This is a very fast procedure, but it relies on the assumption that the background contrast does not change during the trial.

### 2. ROI automatic identification

[[https://github.com/HelmchenLabSoftware/contrast-marker-video-tracker/blob/master/docs/img/mouse-run-overlay.png|alt=mouse-run-overlay]]

A simple Breath-First-Search algorithm, (BFS, known as as bwconncomp in Matlab) can be used to partition a frame into nonzero connected components – the ROI. Clearly, the naive algorithm generates too many regions. Some fake ROI appear due to noise. Some real regions can split because of temporary loss of reflection in the middle of the region under certain angles, or because of another object getting in the way. The most straightforward approach to address this problem is to

1. Merge regions within certain grace radius, thus considering loosely separated regions as one.
2. Deleting all regions that are too small, thus reducing noise.

This approach is good, but imperfect. Currently, the main problem is fingers: in addition to appearing and disappearing ROI, the ROI can also be so close together they merge in the contrast view. This problem is significant for later trace assembly. It will not be possible to separate the 3 finger ROI’s into distinct trajectories with gaps, because the merged ROI will be randomly connected to one of its predecessors, resulting in intersecting trajectories.

The major advantage of this approach is that it only depends on the current frame, and is therefore fault tolerant to loss of pixels. But this by itself does not really solve the problem, as the individual regions found in each frame still will have to be time-connected

### 3. Time-connecting ROI into traces

[[https://github.com/HelmchenLabSoftware/contrast-marker-video-tracker/blob/master/docs/img/l2norm.png|alt=l2norm]]

A recombination algorithm is necessary to combine separated regions together based on the shortest distance. A further algorithm must connect regions disjoint in time according to overlap in their trajectories.

Initially, it is not obvious how are regions connected from frame to frame. At first, connecting regions according to shortest distance makes sense. If there are extra regions unrelated to markings, they will appear and disappear, and may interfere with the above procedure
The extra regions will need to be deleted afterwards. Firstly, delete all regions that are too big or too small to be relevant. Then automatically deleting all regions that only persist in small part of the movie, and then manually deleting entire sequences of persistent regions that are not related to markings.

### 4. Time-connecting traces

[[https://github.com/HelmchenLabSoftware/contrast-marker-video-tracker/blob/master/docs/img/manual-trace-merger.png|alt=manual-trace-merger]]

### 5. Filtering
Finally, all remaining traces that connect to nothing or are persistent noise can be filtered by
Deleting all ROI within certain coordinate and size range
Deleting all traces that are too short and have failed to connect to anything

After filtering, the time-connecting traces can be repeated to improve results.