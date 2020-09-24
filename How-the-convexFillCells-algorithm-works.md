This algorithm is confusing, so I looked at the code and tried to figure it out. This is how it does it:

Assumptions:
* The size_x input parameter is a big number so don't worry about it.
* The polygon input parameter are the vertices of the polygon to fill.
  * The produced outline is a convex hull

Steps:
1. If the polygon parameter has less than 3 elements, return an empty vector.
2. Create the outline from the input polygon vertices using the polygonOutlineCells function.
<img src="outline1.jpg" width="200">

3. Sort the outline vector by the x coordinate value, from least to greatest.
<img src="select_column1.jpg" width="200">

4. Start from the beginning of the outline vector, for every x value, find the Cell with biggest and smallest y value
<img src="select_end1.jpg" width="200">

5. For each x value, push back a Cell into the output vector from the smallest y value to the biggest y value
<img src="fill_column1.jpg" width="200">

At the end the output vector should have every cell that was inside the outline, because it went column by column to find the extrema of the y value for that column.