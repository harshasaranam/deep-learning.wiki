
Introduction:
Here, in this assignment, I performed CNN model on the idmb reviews to find the accuracy and loss on different parameters.
Objectives:
Implementing the Text classification with CNN model with new data set (minimum 5 classes) which is not used in class.
Approaches/methods:
Created demonstrate has numerous layers in which first layer has inserts words into low dimensional vectors and after that utilizing different channel sizes convolution is performed by the following layers.

Workflow:
After gathering the required information, I kept running beneath orders on the model to prepare and anticipate the outcome.

Datasets:
  
Parameters:
Here, I have chosen batch size as my parameter to differentiate the accuracy.














Evaluation & Discussion:
On training the data, we get the following graph as a result from the logs session.
![]( https://github.com/harshasaranam/deep-learning/blob/master/Assignment-02/documentation/1.PNG)
![]( https://github.com/harshasaranam/deep-learning/blob/master/Assignment-02/documentation/2.PNG) 

 



The code that we executed to provide the graph and trained.
![]( https://github.com/harshasaranam/deep-learning/blob/master/Assignment-02/documentation/3.PNG) 





After changing the batch size parameter,
 ![]( https://github.com/harshasaranam/deep-learning/blob/master/Assignment-02/documentation/4.PNG)
On changing the batch size, the time taking to process the data is slow, but accuracy increases.
Batch size is increased from 64 to 256, to differentiate.

Conclusion:
Finally, with the increase in the batch size, accuracy increased and time taking is also increased.
