# Setting up a new project
Creating a new project using the GigXR SDK is very simple. Tutorials for this can be found in the SDK Docs.

# Spatial Awareness
While the tutorials found on the GigXR SDK will create a functional product, to include spatial awareness some features need to be updated.
The following is required for spatial awareness:
- Unity 2021.3.32f1
- OpenXR Plugin 1.11.0
- MRTK
    - Toolkit Examples 2.8.3
    - Toolkit Extensions 2.8.3
    - Toolkit Foundation 2.8.3
    - Toolkit Standard Assets 2.8.3
    - Toolkit Tools 2.8.3

# Expanding on this project
While this project was created by me, it can easily be expanded to include many more scenarios. If future interns or the Nursing department want to build off of this project, please note a few things:
- This project was the first one and may not be the most optimized
- Not all elements of the GigXR SDK are included in the repository due to large file size
- Create a new branch for adding your features

To setup the project on your computer and begin expanding upon it:
- Make sure you have the correct modules, as listed on the GigXR SDK tutorial
- Clone this repository
- In the GigXR SDK, locate this file:
**`Packages/com.gigxr.platform/SpeechSDK/Plugins/iOS/libMicrosoft.CognitiveServices.Speech.core.a`**
- Add it to the cloned repository. This file is too large to store on Github, and this also ensures others cannot create projects using this repository without the GigXR SDK.