## Pharos Core Code Outline

1. The core code implementation of the Pharos system.

Code path: https://github.com/pharos-anonymized/source-code/tree/master/macs

Detailed guidance: https://github.com/pharos-anonymized/source-code/blob/master/pharos/README.md

2. The implementation code of the baseline algorithm.

Code path: https://github.com/pharos-anonymized/source-code/tree/master/pharos-benchmark

Detailed guidance: https://github.com/pharos-anonymized/source-code/blob/master/pharos-benchmark/README.md

3. The implementation code of the visualization system.

Code path: https://github.com/pharos-anonymized/source-code/tree/master/pharos-visual-3d

Detailed guidance: https://github.com/pharos-anonymized/source-code/blob/master/pharos-visual-3d/README.md

## Simulation Experiment Analysis

Visual display of simulation experiment results in the paper.

Dynamic result source file: https://github.com/pharos-anonymized/source-code/tree/master/visualization-results

The dynamic demo of the Pharos visualization platform is as follows:

#### 1. Introduction to Pharos Visualization Platform

​	1)**Visualization Platform URL**: [https://pharos-3d.ezzo.cc/](https://pharos-3d.ezzo.cc/)  
![Platform preview: ](https://github.com/pharos-anonymized/source-code/blob/master/visualization-results/url.GIF) 

​	2)**Loading Inference Result Data**:

- **a) Load Demo Data**: Click the "Load Demo Data" button on the top right corner of the website.  
  ![Demo loading preview: ](https://github.com/pharos-anonymized/source-code/blob/master/visualization-results/load%20demo%20data.GIF)
- **b) Import Inference JSON Result**: After reproducing the code, import the inference JSON result. To obtain the JSON file, refer to the code reproduction guide in the `pharos/README.md` file. Drag and drop the inference JSON file into the website to display the corresponding content.

​	3)**Other Settings**: Toggle various auxiliary lines (e.g., velocity or destination).  
![Settings preview: ](https://github.com/pharos-anonymized/source-code/blob/master/visualization-results/para%20setting.GIF)

#### 2. Experiments for Sec. V-C-2): Collision Avoidance Capability

##### Case 1: Collaborative Collision Avoidance at Intersection

Complete dynamic result:  

before the encounter:

![before the encounter: ](https://github.com/pharos-anonymized/source-code/blob/master/visualization-results/1-1.GIF)

during safe collision avoidance:

![during safe collision avoidance: ](https://github.com/pharos-anonymized/source-code/blob/master/visualization-results/1-2.GIF)

as they keep approaching their destinations:

![as they keep approaching their destinations: ](https://github.com/pharos-anonymized/source-code/blob/master/visualization-results/1-3.GIF)

##### Case 2: Obstacle Adaptive Detour

Complete dynamic result:  

the UAV flies upward along the building: 

![the UAV flies upward along the building: ](https://github.com/pharos-anonymized/source-code/blob/master/visualization-results/2-1.GIF)

the UAV passes through the building: 

![the UAV passes through the building: ](https://github.com/pharos-anonymized/source-code/blob/master/visualization-results/2-2.GIF)

the UAV passed through the building:

![the UAV passed through the building: ](https://github.com/pharos-anonymized/source-code/blob/master/visualization-results/2-3.GIF)

#### 3. Complete Video

Video preview:  

Download the complete video in MOV format: [simulation_video](https://github.com/pharos-anonymized/source-code/blob/master/visualization-results/simulation_video.MOV)  
Note: Since the file is large, please download it for viewing.



