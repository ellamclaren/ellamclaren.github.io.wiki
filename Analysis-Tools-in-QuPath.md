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

<img width="1512" alt="Screenshot 2025-04-24 at 3 49 25 PM" src="https://github.com/user-attachments/assets/0fcc3313-7a28-431b-9ff6-54b0f62df957" />


There are multiple settings that can be adjusted by the user to create a thresholder that meets your specific needs.

**To achieve broad/coarse annotations:**
* Decrease resolution (towards Extremely low)
* Increase smoothing sigma
* Decrease threshold
* Detect on "Average channels"
<img width="1512" alt="Screenshot 2025-04-24 at 4 02 42 PM" src="https://github.com/user-attachments/assets/dddada70-4efc-4a36-a037-f97d5b73ac88" />


**To achieve precise/fine annotations:**
* Increase resolution (towards Full)
* Decrease smoothing sigma
* Increase threshold
* Detect on a specific channel(s)
<img width="1512" alt="Screenshot 2025-04-24 at 4 08 26 PM" src="https://github.com/user-attachments/assets/65791461-98c8-45ca-acca-101848170b1c" />


The overlay displayed on your screen is called a mask. _Since we have not formally created our annotation object yet, this mask overlay is temporary and used to show you where the annotation object will go once created_. Use "_**C**_" on your keyboard to toggle on and off this mask to see if you are happy with the area it is selecting. 

_**Note** that you cannot create two classifiers with the same name, so name each accordingly and in a way that you will remember in the future. If you wish to override an existing classifier, you can create one of the same name and approve the override._

To finalize your annotation object create, select **_Create objects_** then select _**Full image**_ as the coverage area, and adjust your create objects settings (see below). **Note** that if the object classification you selected in "Above threshold" contains a **_`*`_** next to it, then you have selected an "ignored" class. What this means is that in certain instances, these objects will not be displayed, AKA they will be ignored, in the viewer. While this can be useful in some cases, _for simplicity it is often best to select a class for your annotation that does not contain an asterisk_. 
<img width="1512" alt="Screenshot 2025-04-24 at 4 12 46 PM" src="https://github.com/user-attachments/assets/8adaf1d5-cc06-4156-8ad1-97aab76c381c" />

***



## Creating Detection Objects
Compared to annotation objects, detections objects are produced in an automated fashion with user input, not drawn by the user. 

`_**In progress**_`