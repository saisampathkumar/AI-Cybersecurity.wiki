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
### Objective:

The main objective of this assignment is to:

1. Create two attack models using two different shadow models:
* One that uses a shadow model with the same architecture of the target model, but different dataset.
* One that uses a shadow model of a different architecture (a fully connected NN) with the same dataset. 

2. Calculate the precision and recall of both attach models.-
* How do these attack models differ amongst each other and with the attack model created in the ICP. Discuss with numbers and statistics. 
* What are some possible defense mechanisms? Apply at least one that will reduce the precision and recall of the attack model by 15% while keeping the accuracy of the target model as high as possible. 

***

## 1. Membership Attack with Different Data:

### Below is the flowchart of the Code how it works

![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/Lab%202/Documentation/Flowchart%201.png)

### Downloading the CIFAR10 Data

![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/Lab%202/Documentation/Downloading%20Cifar10%20Data.PNG)

### Printing Samples of CIFAR Data

![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/Lab%202/Documentation/Printing%20Samples%20of%20CIFAR10%20data.PNG)

### Defining the model

![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/Lab%202/Documentation/CNN%20Model.PNG)

### Training Target Model

![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/Lab%202/Documentation/Traiing%20CNN%20Model.PNG)

### Training Shadow model

![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/Lab%202/Documentation/Training%20shadow%20model.PNG)


### Defining Attack Model

![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/Lab%202/Documentation/Attack%20Model.PNG)

### Evaluting Models

![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/Lab%202/Documentation/Evaluation%20of%20attack%20model.PNG)

## 2. Membership Attack with Different Architecture Model :

### Below is the flowchart of the Code how it works

![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/Lab%202/Documentation/Flowchart%202.png)

### Downloading both STL10 and CIFAR10 Data

![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/Lab%202/Documentation/Downloading%20both%20Cifar10%20and%20STL10%20Data.PNG)

### Printing Samples of CIFAR and STL10 Data

![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/Lab%202/Documentation/Printing%20Samples%20of%20both%20CIFAR10%20and%20STL10%20data.PNG)

### Defining CNN models

![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/Lab%202/Documentation/Shadow%20Model%20Dense%20or%20Fully%20Connected%20Model.PNG)

### Defining Shadow (Fully connected) model

![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/Lab%202/Documentation/Trainign%20of%20shadow%20model%20for%20diff%20data%20sets.PNG)

### Training Target Model

![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/Lab%202/Documentation/Traiing%20CNN%20Model.PNG)

### Training Shadow model

![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/Lab%202/Documentation/Training%20shadow%20model.PNG)

### Defining Attack Model

![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/Lab%202/Documentation/Attack%20Model.PNG)

### Evaluting Models

![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/Lab%202/Documentation/Evaluation%20of%20attack%20model.PNG)

## OUTPUT:

![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/Lab%202/Documentation/Ouput.PNG)

