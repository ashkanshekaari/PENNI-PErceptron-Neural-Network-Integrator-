### PENNI (PErceptron Neural Network Integrator)

A standalone numerical integration tool for one-dimensional real-valued functions based on feedforward, fully connected multilayer perceptron (MLP) neural networks.

[![https://doi.org/10.5281/zenodo.25537092](https://doi.org/10.5281/zenodo.25537092.svg)](https://doi.org/10.5281/zenodo.25537092)

**Version:** 1.0.0  
**Developer:** Ashkan Shekaari  
**ORCID:** [0000-0002-7434-467X](https://orcid.org/0000-0002-7434-467X)  
**License:** CC BY-ND 4.0

### Overview:
PENNI is a standalone numerical integration tool for one-dimensional real-valued functions based on feedforward, fully connected multilayer perceptron (MLP) neural networks. It is released under the Creative Commons Attribution-NoDerivatives 4.0 International (CC BY-ND 4.0) license.

### System Requirements
- Linux x86_64

### How to run
```bash
chmod +x PENNI.x
./PENNI.x
```
Alternatively, right-click the `PENNI.x` file and select **Execute** to launch the application.

### HOW TO USE:
**Stage 0:** Define your function and the overall domain for training.
**Stage 1:** Configure the function-learning network. Specify the hidden layers, number of epochs, and learning rate. Use the following format to define hidden layers: n_1, n_2, n_3, ..., where n_i represents the number of neurons in the i-th hidden layer.
**Stage 2:** Configure the integral-learning network in the same way as Stage 1. Note that integral learning is performed over multiple intervals within the function domain defined in Stage 0. Therefore, the `Training intervals` field specifies only the number of intervals into which that domain is divided. Gauss-Legendre quadrature is used exclusively to generate reference training values.
**Stage 3:** Specify the integration interval [a, b] and click `3. Predict Integral` to obtain the result.

### MODEL SAVING & LOADING:
You can also save the trained model in a binary format specific to your PENNI problem and load it later for reuse. Once the model is loaded, simply click `3. Predict Integral` to obtain the integration result.

### Author
**Ashkan Shekaari, Ph.D.**
ORCID: https://orcid.org/0000-0002-7434-467X

### Video Tutorial
Watch the following video to learn how to use PENNI:

[How_to_Run](https://github.com/ashkanshekaari/PENNI-PErceptron-Neural-Network-Integrator-/issues/1#issue-7191913667)





