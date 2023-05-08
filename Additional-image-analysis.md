# Line profile analysis
The investigation of line profiles is emphasized in the guide to recognize imaging artifacts. As this typically cannot be done directly at the CT scanner or within the treatment planning system, additional software is needed. 

## ImageJ/FiJi
[ImageJ/Fiji](https://imagej.net/software/fiji/) is a free, open-source image processing software that allows for a straightforward investigation of image data. For installation, please follow the instructions on their website.

CT images can be loaded into Fiji as image stats via ‘File --> Import --> Image Sequence…’ and selecting an image from the stack. In the import dialogue window, no scaling or color space conversion should be selected.  

A line profile can be created by selecting the straight line tool in the control bar (1), drawing the line with a pressed mouse button in the image and pressing Ctrl + K. The line profile opens in a separate window (2). By clicking the “Live” button in the plot window (3), it is possible to immediately plot any adjustment of the line drawn in the image, either by moving the ends or by scrolling through the stack. 

![grafik](https://user-images.githubusercontent.com/118700879/234152751-842e6ea4-2b9d-4f25-9a71-da45317186c8.png)


# Matlab
Line profiles can also be created in Matlab (this requires the Image Processing Toolbox). To load a DICOM image, use the command:

 `image_info=dicominfo(filename);`

 `CTimage=double(dicomread(image_info))*image_info.RescaleSlope+image_info.RescaleIntercept;`

Here, the filename is the full file path and CT image name (e.g.:  filename=[filepath\CTname.dcm];)

To show the CT image:

 `figure, imshow(CTimage,[])`

(To show the image in a specific window level setting, use imshow(CTimage,[lower CT number, upper CT number])
To draw a line profile type the command:

 `improfile`

in the Command Window, and Matlab will automatically open the last figure looked at (note, to ensure that the correct image opens, only have the CT image figure open). Click on the figure where the line profile should start and double-click where the line profile should end. A new figure opens with the line profile.

![grafik](https://user-images.githubusercontent.com/118700879/234153067-95151668-15f6-4e4c-843c-aafa3effdadf.png) 
![grafik](https://user-images.githubusercontent.com/118700879/234153076-9fc200e3-986d-4c1b-953e-4a04545c4719.png)

To have a better control of the placement of the line profile, the position can be specified directly instead of dragging with the mouse, by specifying the coordinates of the start- and endpoint. The command is: 

`improfile(CTimage,[x_start,x_end],[y_start,y_end])`

**Example:**

`%Horizontal line profile:`

`figure, improfile(CTimage,[1,512],[255,255]) 	%Plot the line profile`

`figure, hold on, imshow(CTimage,[]), line([1,512],[255,255]) 	%Plot placement on top of the CT image`

`%Vertical line profile:`

`figure, improfile(CTimage,[255,255],[1,512])	%Plot the line profile`

`figure, hold on, imshow(CTimage,[]), line([255,255],[0,512])	%Plot placement on top of the CT image`


The CT numbers can also be obtained as a vector:

`horizontal_lineprofile=improfile(CTimage,[1,512],[255,255]);`

horizontal_lineprofile is a vector of length 512 containing the CT numbers along the line profile. Note: the line profile will not be plotted in this case. But a plot of the vector can be created in regular way:

`figure, plot(horizontal_lineprofile)`

