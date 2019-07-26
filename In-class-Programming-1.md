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

# Deep Learning with Pytorch:

### 1.

![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/ICP1(Introduction%20to%20AI%20for%20Cybersecurity)/Documentation/1.PNG)

![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/ICP1(Introduction%20to%20AI%20for%20Cybersecurity)/Documentation/2.PNG)

Randomly initialized the weight and bias values and used torch.sum for sum the values and * for multiplication as shown below.

### 2.

Used torch.matmul function for matrix multiplication and the activation function to get the output in the range of 0-1 or -1 to 1. The output is stored in the hidden1 variable. The quantity of concealed units a parameter of the system, regularly called a hyperparameter to separate it from the loads and predispositions parameters. As you'll see later when we examine preparing a neural system, the more concealed units a system has, and the more layers, the better capable it is to gain from information and make exact expectations.

![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/ICP1(Introduction%20to%20AI%20for%20Cybersecurity)/Documentation/3.PNG)

# Neural Network with Pytorch:

### 1.

The cluster size is the number of pictures we get in one cycle from the information loader and go through our system, regularly called a group. Furthermore, shuffle=True tells it to rearrange the dataset each time we begin experiencing the information loader once more. In any case, here I'm simply snatching the primary clump so we can look at the information. We can see underneath that pictures is only a tensor with size (64, 1, 28, 28). Thus, 64 pictures for each cluster, 1 shading channel, and 28x28 pictures.

![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/ICP1(Introduction%20to%20AI%20for%20Cybersecurity)/Documentation/4.PNG)

### 2.

Straighten the group of pictures. At that point fabricate a multi-layer coordinate with 784 information units, 256 shrouded units, and 10 yield units utilizing arbitrary tensors for the loads and inclinations. For the present, utilize a sigmoid actuation for the concealed layer. Leave the yield layer without initiation, we'll include one that gives us likelihood dissemination next.

![](https://github.com/saisampathkumar/AI-Cybersecurity/blob/master/ICP1(Introduction%20to%20AI%20for%20Cybersecurity)/Documentation/5.PNG)

Video:

https://www.youtube.com/watch?v=1L2AvALlb_E&feature=youtu.be