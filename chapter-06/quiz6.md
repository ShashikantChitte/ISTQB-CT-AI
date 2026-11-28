# Quiz 6 – ML – Neural Networks and Testing

**56 multiple-choice questions.** The correct answer is highlighted in **bold**.

---

**Q1. Artificial neural networks were initially intended to:**

- A. Replace databases
- B. Store labels
- C. **Mimic the functioning of the human brain** ✅
- D. Optimize compilers

**Q2. A single-layer perceptron comprises:**

- A. Three layers
- B. Many hidden layers
- C. **One layer, i.e., a single neuron** ✅
- D. No neurons

**Q3. A single-layer perceptron can be used for:**

- A. Clustering
- B. **Supervised learning of classifiers** ✅
- C. Regression only
- D. Reinforcement learning

**Q4. Most current neural networks are:**

- A. **Deep neural networks with several layers** ✅
- B. Decision trees
- C. Rule engines
- D. Single-layer perceptrons

**Q5. A deep neural network can be considered as a:**

- A. Clustering algorithm
- B. **Multi-layer perceptron** ✅
- C. Random forest
- D. Single neuron

**Q6. Which are the three types of layers in a DNN?**

- A. Source, middle and sink
- B. Train, test and validate
- C. **Input, hidden and output layers** ✅
- D. Data, model and rule layers

**Q7. The input layer:**

- A. Contains only hidden neurons
- B. Computes weights only
- C. Gives results to the outside world
- D. **Receives inputs such as pixel values** ✅

**Q8. The output layer:**

- A. Receives pixel values
- B. **Provides results to the outside world** ✅
- C. Holds only biases
- D. Stores training data

**Q9. Hidden layers are made up of:**

- A. Clusters
- B. Datasets
- C. Labels
- D. **Artificial neurons, also known as nodes** ✅

**Q10. In a DNN, each neuron in a layer is connected to:**

- A. Neurons in the same layer only
- B. Only one neuron in the next layer
- C. No other neurons
- D. **Each neuron in the next layer** ✅

**Q11. Each successive layer:**

- A. Has no neurons
- B. Must have exactly one neuron
- C. Must have the same number of neurons
- D. **May have a different number of neurons** ✅

**Q12. The activation value is calculated by each neuron:**

- A. **Except those in the input layer** ✅
- B. Only in the output layer
- C. Only in the input layer
- D. Only in hidden layers

**Q13. The activation function takes as input:**

- A. Only the dataset size
- B. Only the labels
- C. **Previous-layer activation values, connection weights and the neuron's bias** ✅
- D. The test coverage

**Q14. The weights on the connections:**

- A. **Change as the network learns** ✅
- B. Are the labels
- C. Are only set by hardware
- D. Are fixed forever

**Q15. The bias of a neuron in a neural network is:**

- A. **A preset constant, unrelated to the bias in section 2.4** ✅
- B. Discrimination against a group
- C. A type of coverage
- D. A measure of sample bias

**Q16. Activation values are typically centered around zero with a range of:**

- A. 0 to 100
- B. 0 to 10
- C. -100 to 100
- D. **-1 to +1** ✅

**Q17. An activation value of -1 means the neuron is:**

- A. Very interested
- B. Overfitted
- C. **Disinterested** ✅
- D. Untrained

**Q18. An activation value of +1 means the neuron is:**

- A. Untrained
- B. **Very interested** ✅
- C. Random
- D. Disinterested

**Q19. During training, the difference between the actual output and the correct result is:**

- A. Ignored
- B. Added to the labels
- C. Deleted
- D. **Fed back through the network to modify the weights** ✅

**Q20. The weights are modified in order to:**

- A. **Minimize the difference between output and correct result** ✅
- B. Add more layers
- C. Maximize the difference
- D. Delete neurons

**Q21. Training ends when:**

- A. The test set is used
- B. All neurons are deleted
- C. **Outputs produced are considered good enough** ✅
- D. Hardware overheats

**Q22. The perceptron exercise typically shows a perceptron learning which function?**

- A. A sorting algorithm
- B. A clustering task
- C. **An AND function** ✅
- D. A BERT model

**Q23. In the perceptron exercise, the perceptron modifies weights across epochs until:**

- A. **The error is zero** ✅
- B. The data is unlabeled
- C. The bias is deleted
- D. The weights are random

**Q24. Which tool can be used for the perceptron exercise?**

- A. Only a cloud API
- B. Only a GPU
- C. Only specialized hardware
- D. **A spreadsheet or simulation** ✅

**Q25. Traditional coverage criteria such as statement, branch and MC/DC are mandatory in:**

- A. The GDPR
- B. All AI standards
- C. No standards
- D. **Some safety-related standards for imperative code** ✅

**Q26. Traditional white-box coverage gives little value for neural networks because:**

- A. They are too slow
- B. **The same code is run each time the network executes** ✅
- C. Neural networks have no code
- D. They are not tested

**Q27. Neural network coverage measures are mostly based on:**

- A. Hyperparameters
- B. Label counts
- C. Source code lines
- D. **Activation values of neurons** ✅

**Q28. Academic papers on neural network coverage have been published since:**

- A. 2021
- B. **2017** ✅
- C. 2007
- D. 1967

**Q29. Full neuron coverage requires that each neuron achieves an activation value:**

- A. Equal to -1
- B. Greater than 0.75
- C. **Greater than zero** ✅
- D. Equal to +1

**Q30. Neuron coverage is:**

- A. Extremely hard to achieve
- B. Impossible to measure
- C. **Very easy to achieve, with near 100% reached with few test cases** ✅
- D. Only for single-layer networks

**Q31. Neuron coverage may be most useful as:**

- A. **An alarm signal when it is not achieved** ✅
- B. A proof of correctness
- C. A labeling guide
- D. A hardware metric

**Q32. Threshold coverage requires each neuron to exceed:**

- A. **A specified activation threshold** ✅
- B. -1 only
- C. The bias
- D. Zero only

**Q33. The DeepXplore researchers used a threshold of:**

- A. 0.1
- B. 1.0
- C. **0.75** ✅
- D. 0.5

**Q34. DeepXplore found thousands of:**

- A. Label errors
- B. **Incorrect corner case behaviors** ✅
- C. Syntax errors
- D. Hardware faults

**Q35. Threshold coverage was renamed to distinguish it from:**

- A. Sign coverage
- B. Statement coverage
- C. **Neuron coverage with a threshold of zero** ✅
- D. MC/DC

**Q36. Sign-change coverage requires each neuron to reach:**

- A. Only positive values
- B. **Both positive and negative activation values** ✅
- C. Only zero
- D. Values above 0.75

**Q37. Value-change coverage requires each neuron to reach:**

- A. **Two activation values whose difference exceeds a chosen value** ✅
- B. Values above 1
- C. Exactly zero
- D. Only positive values

**Q38. Sign-sign coverage considers:**

- A. Single neurons only
- B. Training data only
- C. **Pairs of neurons in adjacent layers and the signs of their activations** ✅
- D. Whole layers only

**Q39. Sign-sign coverage is similar in concept to:**

- A. Branch coverage
- B. **MC/DC for imperative source code** ✅
- C. Statement coverage
- D. Boundary value analysis

**Q40. In sign-sign coverage, when the sign of a first-layer neuron changes, what must be true of second-layer neurons?**

- A. No neurons change sign
- B. All neurons change sign
- C. All neurons become zero
- D. **One neuron changes sign while all other neurons keep their sign** ✅

**Q41. Which tool implements a nearest-neighbor approach to coverage?**

- A. Kaggle
- B. Keras
- C. DeepXplore
- D. **TensorFuzz** ✅

**Q42. Which statement about statement and decision coverage is true?**

- A. **They have little objective evidence of relative effectiveness despite 50+ years of use** ✅
- B. They were created in 2017
- C. They are proven best
- D. They apply only to neural networks

**Q43. Statement and decision coverage are mandated for software in:**

- A. Spreadsheets only
- B. Social media only
- C. **Safety-related applications such as medical devices and avionics** ✅
- D. Games only

**Q44. Coverage for neural networks is:**

- A. Mandated by the GDPR
- B. A mature field
- C. **A new research area with little objective evidence of effectiveness** ✅
- D. Only for hardware

**Q45. In a deep neural network, information passes:**

- A. Randomly
- B. Only within a layer
- C. **From the input neurons to the output neurons** ✅
- D. From output to input only

**Q46. In supervised neural network training, the correct results come from:**

- A. The activation function
- B. **Labeled data** ✅
- C. Random noise
- D. Test coverage

**Q47. Monitoring and improving coverage supports:**

- A. Hardware selection
- B. Removal of the test object
- C. **The design of new test cases and increased confidence in the test object** ✅
- D. Deleting the network

**Q48. The weights in a neural network are adjusted:**

- A. Only once at the start
- B. **Gradually as more training data is fed through** ✅
- C. Only at deployment
- D. Never

**Q49. Which layer would receive pixel values from a camera?**

- A. The output layer
- B. A hidden layer only
- C. **The input layer** ✅
- D. No layer

**Q50. A value in the output layer might signify:**

- A. The layer count
- B. **The likelihood that the input image is a cat** ✅
- C. The test coverage
- D. The number of epochs

**Q51. Which is true about the activation function?**

- A. It has no inputs
- B. **Different activation functions can result in different activation values** ✅
- C. It only uses labels
- D. All give identical values

**Q52. Why does neuron coverage hold little value as a strong criterion?**

- A. It requires labeled data
- B. It is too difficult to reach
- C. It needs special hardware
- D. **Almost 100% is reached with very few tests** ✅

**Q53. Which coverage uses pairs of neurons in adjacent layers?**

- A. Value-change coverage
- B. Neuron coverage
- C. **Sign-sign coverage** ✅
- D. Threshold coverage

**Q54. Which coverage requires reaching both positive and negative activations?**

- A. Threshold coverage
- B. **Sign-change coverage** ✅
- C. Neuron coverage
- D. Sign-sign coverage

**Q55. Which coverage requires an activation difference exceeding a chosen value?**

- A. Neuron coverage
- B. Sign-change coverage
- C. Threshold coverage
- D. **Value-change coverage** ✅

**Q56. Which coverage requires activation greater than zero for each neuron?**

- A. **Neuron coverage** ✅
- B. Sign-sign coverage
- C. Value-change coverage
- D. Threshold coverage
