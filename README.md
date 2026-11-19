# Qualisys PAF – Visual3D/Sift and Prisma Pose example

## Getting started
To download this example project to your computer, you can either:

* [Click here](https://github.com/qualisys/paf-visual3d-example/archive/refs/heads/main.zip) to download it as a zip file.
<br>_— or —_
* Clone this repository to your computer.

## Preparing QTM project
There are two ways to set up the project for QTM:
1. If you are going to use this example in a single project:
    1. Unzip the source code (zip) file, delete the Settings.qtmproj file, and copy the remaining content into a QTM project
2. If you plan to create multiple projects based on this example, follow these steps to make the example available in the New Project dialog in QTM:
    1. Unzip the source code (zip) file to ```C:\Program Files\Qualisys\Qualisys Track Manager\Packages```
    2. Name the folder `Prisma Markerless Example`
    3. Delete Settings.qtmproj. This makes the example available in QTM.
    4. Go to QTM > File > New Project and create a new project. Check the `Use Analysis Module` box and select Prisma Markerless Example.

## Preparing for processing
This example can be used as a starting point for both markerbased project using Sports marker set and Prisma Pose markerless project. Markerbased example data are included in this project, but sessions with video data for Prisma Pose example must be downloaded separately. Follow these steps for using this example with video data:
1. Download data from Qualisys File Library (https://qfl.qualisys.com/#!/project/markerless-example-data-for-prisma).
2. Extract the downloaded .zip file into the `Data` folder of the project.
3. To process the data, click on **Start Processing** button and choose either **Solving Prisma Pose** or **Visual3D Processing**. For markerless processing Prisma Pose skeleton must be solved before Visual3D processing can be started.

Either Visual3D or Sift can be used with this example. Sift will run the same script and generate the same output files as Visual3D. 

### Visual3D processing

1. Install Visual3D.
2. In QTM, set Project Options > Miscellaneous > Folder Options for "Visual3D" to ```C:\Program Files\Visual3D x64\Visual3D.exe``` (adapt if Visual3D is installed at different location).

### Sift processing

1. Install Sift.
2. In QTM, set Project Options > Miscellaneous > Folder Options for "Visual3D" to ```C:\Program Files\Sift\Sift.exe``` (adapt if Sift is installed at different location).

## Resources for using the Qualisys Project Automation Framework (PAF)

The purpose of the ***Project Automation Framework*** (PAF) is to streamline the motion capture process from data collection to the final report. This repository contains an example project that illustrate how PAF can be used to implement custom automated data collection in [Qualisys Track Manager (QTM)](http://www.qualisys.com/software/qualisys-track-manager/), and how QTM can be connected to a processing engine. 

### PAF Documentation

The full documentation for PAF development is available here: [PAF Documentation](https://github.com/qualisys/paf-documentation).


### PAF Examples

Our official examples for various processing engines:
- [AnyBody](https://github.com/qualisys/paf-anybody-example)
- [Cleanse](https://github.com/qualisys/paf-cleanse-example)
- [Excel](https://github.com/qualisys/paf-excel-example)
- [Matlab](https://github.com/qualisys/paf-matlab-example)
- [OpenSim](https://github.com/qualisys/paf-opensim-example)
- [Python](https://github.com/qualisys/paf-python-example)
- [Theia Markerless](https://github.com/qualisys/paf-theia-markerless-example)
- [Theia Markerless Comparison](https://github.com/qualisys/paf-theia-markerless-comparison-example)
- [Theia Markerless True Hybrid](https://github.com/qualisys/paf-theia-markerless-true-hybrid-example)
- [Theia Markerless Multisubject](https://github.com/qualisys/paf-theia-markerless-multisubject-example)
- [Visual3D](https://github.com/qualisys/paf-visual3d-example)

_As of QTM version 2.17, the official Qualisys PAF examples can be used without any additional license._
