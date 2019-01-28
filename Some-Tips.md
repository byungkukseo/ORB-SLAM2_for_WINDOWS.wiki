forked from [phdsky/ORBSLAM24Windows](https://github.com/phdsky/ORBSLAM24Windows)

## Tested Build Env.
Cmake-3.9.5/Visual Studio 2015-update3
- Opencv-3.3.1 (>2.8)
- Third party libs-included versions (DBoW2, g2o, Pangolin)

## Build Issues
1. DBoW2
- Cmake configure error: Add "OpenCV_DIR"
2. g2o
- VS build set: Add "WINDOWS" in "g2o project->Properties->C/C++->Preprocessor Definitions"
3. Pangolin
- VS project build fail ("cannot open input file 'pthread.lib'"): Ignore 
4. ORBSLAM24Windows
- Cmake configure error (automatically done, but): Check paths "EIGEN3_INCLUDE_DIR", "OpenCV_DIR (Build folder)", "Pangolin_DIR (Build folder)"
- Vs compile error ("back_inserter is not a member of std"): Add "#include <iterator>" in "ORBextractor.cc"

## Run Examples
(descriptions from the original project: [ORB_SLAM2](https://github.com/raulmur/ORB_SLAM2))

1. Monocular examples
- TUM dataset: ./Examples/Monocular/mono_tum Vocabulary/ORBvoc.txt Examples/Monocular/TUMX.yaml PATH_TO_SEQUENCE_FOLDER
- KITTI dataset: ./Examples/Monocular/mono_kitti Vocabulary/ORBvoc.txt Examples/Monocular/KITTIX.yaml PATH_TO_DATASET_FOLDER/dataset/sequences/SEQUENCE_NUMBER
- EuRoC dataset: ./Examples/Monocular/mono_euroc Vocabulary/ORBvoc.txt Examples/Monocular/EuRoC.yaml PATH_TO_SEQUENCE_FOLDER/mav0/cam0/data Examples/Monocular/EuRoC_TimeStamps/SEQUENCE.txt 

2. Stereo examples
- KITTI dataset: ./Examples/Stereo/stereo_kitti Vocabulary/ORBvoc.txt Examples/Stereo/KITTIX.yaml PATH_TO_DATASET_FOLDER/dataset/sequences/SEQUENCE_NUMBER
- EuRoC dataset: ./Examples/Stereo/stereo_euroc Vocabulary/ORBvoc.txt Examples/Stereo/EuRoC.yaml PATH_TO_SEQUENCE/mav0/cam0/data PATH_TO_SEQUENCE/mav0/cam1/data Examples/Stereo/EuRoC_TimeStamps/SEQUENCE.txt
