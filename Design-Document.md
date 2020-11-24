## Design Overview
This software is written in Python with the help of many libraries such as Tkinter, matplotlib, numpy, gpxpy, geopy, etc. The GUI is fairly simple and easy to use for the general public.

## Intended Audience
This document is intended for developers, software designers for further up-gradation and editions to the software.

## Design
<b>Select Folder</b>: A folder containing directories of different riders which contains GPX files to be selected which are then processed to generate meaningful data.

<b>Segment Processing</b>: Receives latitude and longitude of starting and ending points and provides stats like elevation gain, distance, and speed. A graph between speed and trip is also plotted to analyze performance on different trips. If the path between points is not unique then the user is required to give an additional midpoint.

<b>Overall Stats</b>: With the compiled data, different key statistical operations are performed such as mean and min/max, and these are shown on the applications top right frame window for quick insights.

<b>Comparing rider statistic</b>: After selecting the primary rider whose data is to be monitored. This feature gives the ability to select another rider from the drop-down and show the second persons statistics on the top right window for comparison between the two riders.

<b>Pictoral Representation</b>: After Parsing and processing data it is compiled to generate overall statistics for daily activities. For a user to track his/her performance and check if he/she can further improve on that physical activity or compare them with other users, three separate plots are made for the following factors vs Date: 
* Distance Covered
* Elevation gain
* Average Speed
