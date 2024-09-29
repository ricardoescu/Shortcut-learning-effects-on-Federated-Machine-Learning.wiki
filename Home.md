
# Setup

## Models
1. A Federated ml model (FL) for image classification is developed.
2. A Centralized equivalent ml model is also developed to work as baseline, making it easier to observe what effects are purely because of the different structures. Both models share the same Convolutional Neural Network.

## Datasets
1. The main dataset for the experiment is MNIST, which is converted to 3 channels so that the same CNN can be used for it and the next datasets.
2. Three new datasets are created: cMNIST A, cMNIST B, and cMNIST C.
3. For each of those new datasets, each class (number) gets assigned one single color, thus each color map consists of 10 colors. 
4. Each dataset gets assigned a different color map.
5. These new datasets are generated with the intention of creating the spurious correlations. As the colors differ between datasets, conflicts are created.
6. As a full coloring is used, the spurious correlation becomes quite strong. Further experiments can be carried out by using just colored dots, for example.

## Experiments
1. 9 experiments are carried out.
2. Experiments 1-5 only use the data from MNIST and cMNIST-A for training.
3. Experiment 6-9 Use the data from MNIST, cMNIST-A and cMNIST-B for training.
4. Experiments 1-8 use 4 clients in the federated setting. Experiment 9 is the only exception, using just 3.
5. All experiments have the same principle: An x amount of clients will belong to MNIST and the rest to 1-2 versions of cMNIST.
6. To mimic the settings in the centralized baseline, instead of diving by clients, the division consists of using a dataset with percentages that correspond to the FL equivalent. Thus:
   1. If in experiment 1 FL only One client receives cMNIST-A and clients 2, 3 and 4 receive MNIST. then: 1/4 of the dataset in centralized learning (CL) will belong to cMNIST-A and the other 75% will belong to MNIST.

### Experiment dataset divisions:
#### First group (1-5): MNIST and cMNIST A datasets used for training
Experiment 1: Client 1 has only cMNIST-A data, clients 2, 3 and 4 have only MNIST data.
Experiment 2: Clients 1, and 2 have only MNIST data. Clients 3 and 4 have only cMNIST A data.
Experiment 3: Clients 1, 2 and 3 have only cMNIST-A data. Client 4 has only MNIST data.
Experiment 4: All 4 clients have only cMNIST-A data
Experiment 5: All clients have only MNIST data. This could be considered the 'baseline' within FL.

#### Second group (6-9): MNIST, cMNIST A, cMNIST B datasets
Experiment 6: Client 1 has only cMNIST A data, client 2 has only cMNIST B data, clients 3 & 4 have only MNIST data
Experiment 7: Client 1 has only MNIST, client 2 has cMNIST B, clients 3 & 4 only cMNIST A.
Experiment 8: Clients 1 & 2 get only cMNIST A, clients 3 & 4 get only cMNIST B
Experiment 9 (3 clients): Client 1 has only cMNIST A, client 2 gets only cMNIST B, client 3 gets only MNIST.

## Optimizer
1. Further experiments are carried out to observe the behaviour of the learning when using the Adam optimizer vs the SGD optimizer.

## Training
1. All models are trained throughout 10 epochs.
2. Every experiment is repeated 3 times to get the Standard Deviation.
3. In FL first all clients are individually trained and then the parameters are directly passed to the global model. The strategy used is FedAvg.
4. The loss function uses the MNIST validation set.
5. Before training, datasets are divided in subsets of 4 (or 3 for experiment 9), and one of these is assigned at random to the corresponding client
   1. For example, in experiment 1 cMNIST A is divided in 4 subsets, and in each iteration of the experiment, client 1 will receive one of those subsets at random.

## Testing
### Test sets
All 4 datasets possess a different test set.
3 types of testing:
1. Bias 'neutral', corresponding to the MNIST test set, as no artificially injected spurious correlations are present.
2. Bias 'aligned', corresponding to cMNIST A test set, as for experiments 1-5 this is the bias during training.
3. Bias 'conflicting', corresponding to cMNIST B test set for experiments 1-5, due to the conflict with the bias introduced by cMNIST A.
cMNIST C test set is an extra bias conflicting test set used primarily for experiments 6-9 due to the cMNIST B usage.

### Test settings
Testing is conducted in three stages for FL.
#### Stage 1:
1. Each individual client is tested using the mnist validation set

#### Stage 2
1. After passing the parameters from all clients, the newly updated model is tested against MNIST, cMNIST A and cMNIST B test sets.
2. The results from this does not contribute to the training at any point.

#### Stage 3
1. Once training is fully finished, a final round of testing is carried out using the MNIST, cMNIST A, cMNIST B, and cMNIST C test sets.

- The centralized model only has Stage 2 and 3 of testing due to it not having clients.
