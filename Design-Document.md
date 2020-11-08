## Design Document
This document gives details regarding design of the application

## Environment
The implementation is done in Python with additional packages used ie. matplotlib, tkinter, gpxpy, geopy.

## Design
<b>Select Folder</b>: A folder containing GPX files is to be selected which is then processed to generate meaningful data.

<b>Segment Processing</b>: Receives latitude and longitude of starting and ending points and provides stats like elevation gain, distance and speed. A graph between speed and trip is also plotted to analyse performance on different trips. If the path between points is not unique then user is required to give an additional midpoint.

<b>Overall Stats</b>: Processes all the data present in the folder to generate plot of speed vs date, distance vs date and elevation gain vs date. Also give a summary of important stats like maximum speed attained, average distance and elevation gain.