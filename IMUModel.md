Current Prototype
    - EyeDA uses a Raspberry Pi camera and processor to alert the driver when distracted, but is less accurate than traditional computer vision approaches.
    - The current version of EyeDA is insufficient in several key areas, including its slow overall performance, physical size, and reliance on image processing. A more advanced approach, such as the use of a neural network, is required to overcome these limitations. Techniques for detecting driver behavior that rely on visual features, such as cameras, may be ineffective due to changes in light intensity and perceived intrusiveness.![](https://firebasestorage.googleapis.com/v0/b/firescript-577a2.appspot.com/o/imgs%2Fapp%2Fexpertise%2F3MqcVumIOQ.png?alt=media&token=9f14ace2-90e5-4d77-8458-5053d41a1b45)
- Future Prototype
    - The students propose to use an IMU and a microphone to create a novel Neural Network that can be implemented on low-power devices such as the NVIDIA Jetson Nano.
    - They propose a neural network that uses sensory inputs such as a six-axis IMU ( Inertial measurement unit comprising a GPS and a gyroscope) and microphone data to classify driver behavior. Using a microphone allows for the collection of more diverse data and helps the neural network more accurately classify driver behavior. To improve the accuracy of the neural network in detecting distracted driving, they propose to preprocess the microphone data by dividing it into three distinct branches based on pitch.
- Challenges
    - The challenges in developing their neural network for detecting distraction in drivers include identifying the optimal method for preprocessing microphone input data to detect distraction, lacking accuracy in the neural network, and implementing a feature that can distinguish between instances of manual and autonomous driving.
- Proposed actions
    -  Scout for potential datasets, create a preprocessing algorithm, train a CNN, compare the network with other industry standards, optimize architecture, compress for smaller processors and faster frame rates, and fine-tune and explore next steps.

