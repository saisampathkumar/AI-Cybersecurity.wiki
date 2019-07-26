**Name**: Sai Sampath Kumar Raigiri

**Class Id**: 15

**Mail Id**: srtwr@mail.umkc.edu

**Professor**: Yug Yung Lee

**Course**: AI Cyber Security
***
### Team Details:

1. Name: Sai Sampath Kumar Raigiri

   Class Id: 15
2. Name: Anvesh Mandadi

   Class Id: 20

***

## Inference and Validation:

inference engine. In the field of Artificial Intelligence, the inference engine is a component of the system that applies logical rules to the knowledge base to deduce new information. The first inference engines were components of expert systems.

validation is one method used by software analysts to gain that trust. AI systems have features that make them hard to check using conventional Validation methods. Nevertheless, as we show in this article, there are enough alternative readily-available methods that enable the Validation of AI software.

Firstly we have downloaded the test and train data and define the transform to normalize data. The objective of validation is to quantify the model's exhibition on information that isn't a piece of the preparation set. The execution here is dependent upon the designer to characterize, however. Normally this is simply exactness, the level of classes the system anticipated accurately. Different alternatives are exactness and review and top-5 blunder rate. We'll concentrate on exactness here. First I'll complete a forward go with one group from the test set.


![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/ICP2(Saving%20and%20loading%20DL%20models)/Documentation/5.1.PNG)


Now we can check if the anticipated classes coordinate the names


![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/ICP2(Saving%20and%20loading%20DL%20models)/Documentation/5.2.PNG)


Now we have to compute the level of right expectations


![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/ICP2(Saving%20and%20loading%20DL%20models)/Documentation/5.3.PNG)

The system is untrained so it's creation arbitrary speculations and we should see an exactness around 10%. Presently we should prepare our system and incorporate our approval pass so we can quantify how well the system is performing on the test set.


![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/ICP2(Saving%20and%20loading%20DL%20models)/Documentation/5.4.PNG)

### Plotting the results


![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/ICP2(Saving%20and%20loading%20DL%20models)/Documentation/5.5.PNG)

### OVERTRAINING Results:

![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/ICP2(Saving%20and%20loading%20DL%20models)/Documentation/5.6.PNG)

*** 

## Saving and Loading Modules:

The ultimate goal of any learning project is to find the best model, the one the fits just right to the training set and generalizes well, So it makes sense you check every iteration if the model achieves a better score on your own metric and save it if so. 

![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/ICP2(Saving%20and%20loading%20DL%20models)/Documentation/6.1.PNG)

![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/ICP2(Saving%20and%20loading%20DL%20models)/Documentation/6.2.PNG)

### Training the network:

![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/ICP2(Saving%20and%20loading%20DL%20models)/Documentation/6.3.PNG)

### Saving the trained model.

A checkpoint is a python dictionary that typically includes the following:

* The network structure: input and output sizes and Hidden layers to be able to reconstruct the model at loading time.

* The model state dict: includes parameters of the network layers that are learned during training, you get it by calling this method on your model instance.
model.state_dict()

* The optimizer state dict: In case you are saving the latest checkpoint to continue training later, you need to save the optimizer’s state as well.
you get it by calling this method on an optimizer’s instance.
optimizer.state_dict()

* Additional info: You may need to store additional info, like a number of epochs and your class to index mapping in your checkpoint.

![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/ICP2(Saving%20and%20loading%20DL%20models)/Documentation/6.4.PNG)

![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/ICP2(Saving%20and%20loading%20DL%20models)/Documentation/6.5.PNG)

***

## Loading Image Data:

Reconstruct the model from the structure saved in the checkpoint. Load the state dict to the model. Freeze the parameters and enter evaluation mode if you are loading the model for inference.

![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/ICP2(Saving%20and%20loading%20DL%20models)/Documentation/7.1.PNG)

![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/ICP2(Saving%20and%20loading%20DL%20models)/Documentation/7.2.PNG)

![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/ICP2(Saving%20and%20loading%20DL%20models)/Documentation/7.3.PNG)

## Reference:

* https://jakeds.kz/?p=583

* https://medium.com/udacity-pytorch-challengers/saving-loading-your-model-in-pytorch-741b80daf3c

* https://pytorch.org/tutorials/beginner/saving_loading_models.html

