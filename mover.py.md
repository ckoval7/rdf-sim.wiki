## mover.py
Interpolates straight line coordinates between waypoints and generates a list to simulate real time movement. Returns a list of tuples.

### def interpolate_two_points(coord1, coord2, speed, resolution)
Interpolates straight line path between two waypoints.

* coord1
    - tuple, coordinates of point A

* coord2
    - tuple, coordinates of point B

* speed
    - float, speed of moving object in meters per second.

* resolution
    - float, Generally the refresh rate of the loop running the moving object. Determines how many points to generate based on speed.

### interpolate_all_points(waypoints, speed, resolution)
Takes a list of waypoints and interpolates a full list of coordinates to create a path that starts at point 0 and returns to point 0.

* waypoints
    - list of tuples, all waypoints to interpolate.

* speed
    - float, speed of moving object in meters per second.

* resolution
    - float, Generally the refresh rate of the loop running the moving object. Determines how many points to generate based on speed.