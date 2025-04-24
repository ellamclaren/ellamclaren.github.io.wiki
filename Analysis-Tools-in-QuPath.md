## Object Hierarchies

Before getting started in QuPath it is important to understand some important nomenclature. There are two main types of objects in QuPath, **_annotations_** and **_detections_**.

<img width="1132" alt="Screenshot 2025-04-24 at 3 33 38 PM" src="https://github.com/user-attachments/assets/f4f86eb6-9253-40fd-9efa-13134784f5bc" />

While this is not always the case, often in our standard analysis annotation objects are user created and contain detection objects (cells, etc.) within them. _For example, if your input image is a section of the brain, an outline of the whole brain tissue would be the annotation object, and any cell objects within this annotation would be our detections._

 
***


## Creating an Annotation Object
There are multiple methods to create annotations in QuPath. I will walk through some of the most common examples below.

### Manual Annotations Using the Annotation Toolbar
At the top of the QuPath window there is an icon toolbar. The toolbar contains a variety of manual annotation options including: **rectangle, ellipse, line, closed polygon, polyline, brush, and wand.**
<img width="1512" alt="Screenshot 2025-04-24 at 3 35 39 PM" src="https://github.com/user-attachments/assets/b9425aa3-9eb6-4633-a9cc-d77220cc3b2c" />

When you select one of these drawing tools, you can drag across your image to define the region where you would like your annotation to go. Notice the maximum size of your annotation is limited to the bounds of your image. 

Your annotation turning **yellow** indicates that object is **selected** and thus **editable**. Right click on your annotation to delete, classify, or lock your object from further edits if so desired. Double click outside your annotation object to unselect it.
<img width="1512" alt="Screenshot 2025-04-24 at 3 44 10 PM" src="https://github.com/user-attachments/assets/97738866-6328-4d58-97e6-abf9c10e1977" />

### Automated Annotation Creation
Manual annotations can be helpful if you have few images to work with or have very specific regions of your image that you would like to analyze (only colon crypts for example). If you prefer a method that is fast and scalable with minimal user input, you may reach for a _**threshodler**_. 
<img width="1920" alt="Screenshot 2025-04-24 at 3 49 25 PM (2)" src="https://github.com/user-attachments/assets/f4949a1d-e309-4d27-805d-41e858801b01" />

