This is a noise detector program where it will show the volume of the noise detected and the status .
It uses different librarys to open and capture the camera and detect the noise.
As soon as the camera opens,it will start monitoring the object on the camera
once it here's some noise,it will calculate the volume and alert the user if the volume is very high.
The first time it detects some noise,it will create a .csv file where in every time there is a noise
the exact current time with volume will go on adding to the file
as long as it is it the given range.
Once over the range,the file is closed and saved.
If the volume is greater than a particular value then it will capture the image of the object in front of the camera.
Once it captures the image,it will automatically reset itself ready to repeat the process again.
All the texts are shown as labels with huge bright colours on the frame.
All librarys used are:-
  1. sounddevice - for capturing the audio
  2. numpy - for calculations of volume
  3. tkinter - for creating the layout of the gui with the labels,colours and different widgets
  4. time - for giving the exact current time
  5. csv - to save the log book with the current time and volume in a csv(comma sepearted value) format
  6. cv2 - for controlling the camera,like opening it,capturing the image and creating the frame for the image to get captured
  7. threading - helps in running every thing simultaneously without slowing down or giving any error,like capturing the image,calculating the volume and filling
     the log book at the same time.
