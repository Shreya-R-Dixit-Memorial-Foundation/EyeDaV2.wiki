# EyeDa V2

Welcome to the EyeDaV2 wiki!

 These are the device goals for EyeDa V2:

1. Add the following sensors
    1. Camera (Inside and Outside)
    2. Accelerometer
    3. Gyroscope
    4. Microphone
    5. Olfactory Sensor

The Algorithm that EyeDa will implement will be a combination of supervised and unsupervised learning models to classify driver behavior. The reason for this is simple, since there is a limited amount of labeled data set available and the ability to label more data is inefficient. Supervised Learning Models also require a lot more compute power, so instead EyeDa will first use all the data from these sensors in an Unsupervised Learning model, and as soon as the model detects an anomaly, the supervised model will kick in to classify the result.

The main advantages with such an approach are

1. Needs less labeled data
2. Allows for efficient computing and Storage
3. Easier to code and Faster Development

The main disadvantages to such an approach are:

1. May affect the accuracy
2. The supervised model may never end up using majority of the sensor data
    1. Since we only have labeled data set for Inside Images so the other 5 sensors will be useless.

Now that we have a basic idea of EyeDa V2. Here are the proposed Deadlines

[https://calendar.google.com/calendar/embed?src=nbu5p4594b9s42f1u6r7bqhv7c%40group.calendar.google.com&ctz=America%2FChicago](https://calendar.google.com/calendar/embed?src=nbu5p4594b9s42f1u6r7bqhv7c%40group.calendar.google.com&ctz=America%2FChicago)

For EyeDa V2, the tasks will be divided into 3 subcategories

### Coding → Abhi

<aside>
💡 This category will involve the coding and the algorithms part of the project

</aside>

By April 3rd - We need to determine the algorithms used for unsupervised learning models and  how to get started with that. 

### Build → Mr.Batchu

<aside>
💡 This category will involve the Cading, prototyping, and building the EyeDa Case

</aside>

By April 3rd - We need to browse and get started with a piece of hardware that we can use that will have the compute power to run our algorithms while having IO for all the sensors. 

### Business/ Marketing → Mr.Dixit

<aside>
💡 This category will involve scheduling outreach event, talks and competition.

</aside>

By April 3rd - We need to get a rough draft for MN Cup. 

# EyeDa V2 should be a finished product by May30th.

Lets now build our time table backwards.