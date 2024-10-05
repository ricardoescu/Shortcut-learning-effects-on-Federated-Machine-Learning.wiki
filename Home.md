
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



# Main results
## General Spurious correlations effects
1. Decreased performance
2. More time before reaching convergence
![image](https://github.com/user-attachments/assets/52618c92-fddc-4ff4-92cd-62c61d0b13e8)

3. Better accuracy if the spurious correlations are allowed
![image](https://github.com/user-attachments/assets/41ca0c5c-dad7-4d5b-8ec3-bfdda516901d)


Compare just the effects in 5 first experiments
## Optimizer selection: SGD vs Adam

### Client by client
Choose like a couple experiments
Exp2 
![image](https://github.com/user-attachments/assets/f7183d91-0047-49c4-bb01-772ae40eac0c)
![image](https://github.com/user-attachments/assets/959beedf-806d-4f5e-8f75-f15b114776c7)
### Tests
![image](https://github.com/user-attachments/assets/690d2d4d-9de1-4283-ab07-fc15edde1ee8)
![image](https://github.com/user-attachments/assets/113060a0-0ef1-404f-ac28-1dafc9adfc00)


![image](https://github.com/user-attachments/assets/d6830081-62c2-4fc7-9a83-9b4c54785092)
![image](https://github.com/user-attachments/assets/ade0e8a8-860e-4c39-94fd-406179fdebac)


## Training with conflicting datasets
Natural regularizer
Experiment 2 vs experiment 6
![image](https://github.com/user-attachments/assets/a85cd69a-5143-4e23-9df4-8e6d20ce347c)
![image](https://github.com/user-attachments/assets/f0231b04-2502-4a1f-ba1d-0f502d30cbf9)
![image](https://github.com/user-attachments/assets/1e4e3b63-d69e-4972-842f-148caf372b44)
![image](https://github.com/user-attachments/assets/0369615c-0d27-4f40-84d5-aa42273ca01f)


exp4 vs exp8
![image](https://github.com/user-attachments/assets/47afd1db-deeb-4b01-b91c-3e5fda60a2d7)

## FL reaction to SC vs Centralized reaction
![image](https://github.com/user-attachments/assets/0bb1cc06-c8f7-49ca-a134-d7aae4918e24)
![image](https://github.com/user-attachments/assets/25d119f5-1870-44ab-b685-3c7e2341053e)
![image](https://github.com/user-attachments/assets/1b908c5e-74ed-4b00-bd3d-a37b5fa993d7)













# Bibliography
1. McMahan, H. B., Moore, E., Ramage, D., Hampson, S., & Arcas, B. A. y. (2017). Communication-Efficient Learning of Deep Networks from Decentralized Data. ArXiv:1602.05629 [Cs]. http://arxiv.org/abs/1602.05629
2. Németh, Gergely Dániel, Lozano, M. Á., Quadrianto, N., & Oliver, N. (2022). A Snapshot of the Frontiers of Client Selection in Federated Learning. ArXiv.org. https://arxiv.org/abs/2210.04607
3. Shaheen, M., Farooq, M. S., Umer, T., & Kim, B.-S. (2022). Applications of Federated Learning; Taxonomy, Challenges, and Research Trends. Electronics, 11(4), 670. https://doi.org/10.3390/electronics11040670
4. Chang, H., & Shokri, R. (2023). Bias Propagation in Federated Learning. ArXiv.org. http://arxiv.org/abs/2309.02160
5. Qiu, G., Kuang, D., & Goel, S. (2024). Complexity Matters: Dynamics of Feature Learning in the Presence of Spurious Correlations. ArXiv.org. http://arxiv.org/abs/2403.03375
6. Bharati, S., Mondal, M. R. H., Podder, P., & Prasath, V. B. S. (2022). Federated learning: Applications, challenges and future scopes. International Journal of Hybrid Intelligent Systems, 1–17. https://doi.org/10.3233/his-220006
7. Wang, X., Zhao, H., Nahrstedt, K., & Koyejo, S. (n.d.). Robust and Personalized Federated Learning with Spurious Features: an Adversarial Approach. Retrieved September 29, 2024, from https://neurips2021workshopfl.github.io/NFFL-2021/papers/2021/Wang2021.pdf
8. Ye, W., Zheng, G., Cao, X., Ma, Y., & Zhang, A. (2024). Spurious Correlations in Machine Learning: A Survey. ArXiv.org. http://arxiv.org/abs/2402.12715
9. Pan, Z., Jiashi, F., Chao, M., Caiming, X., Hong, H., Steven Chu, & Weinan, E. (2020). Towards Theoretically Understanding Why Sgd Generalizes Better Than Adam in Deep Learning. Advances in Neural Information Processing Systems, 33. https://proceedings.neurips.cc/paper/2020/hash/f3f27a324736617f20abbf2ffd806f6d-Abstract.html
10. Nagarajan, V., Andreassen, A., & Neyshabur, B. (2020). Understanding the Failure Modes of Out-of-Distribution Generalization. ArXiv.org. http://arxiv.org/abs/2010.15775