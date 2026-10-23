# Overview

Track reconstruction is done in a series of steps:
1. SSD raw hit clustering
2. Line segment creation using clusters
3. 3d Space point creation using line segments
4. Track segment creation using space points
5. Track reconstruction

A SSD cluster is a group of contiguous SSD channels.  Due to charge sharing across strips, we often see neighboring strips with an energy deposit above threshold.  This is a good thing, as it improves our position resolution.  A line segment is simply the conversion of the (station, plane, mean cluster strip) to a line segment in our global coordinate system.  A 3d space point is a "crossing" of two line segments from SSD planes in the same station.  And a track segment represents the trajectory of a particle in one of the three regions of the spectrometer: upstream of the target (region 1), between the target and magnet (region 2) and downstream of the target (region 3).  Finally, a track represents the trajectory and has the reconstructed momentum of the charged particle.  The reconstructed momentum effectively comes from the "bend" through the magnet, or the difference between the track segment 2 and 3 angles.

# SSD Raw Hit Clustering
See [doc-dB XYZ](http://emphatic-docdb.fnal.gov/url) for details.

# Line segment creation using clusters

# 3D space point creation using line segments

# Track segment creation using 3D space points

# Track reconstruction