# KSOM - Kohonen Self-Organizing Map Implementation

## Overview
This project implements a Kohonen Self-Organizing Map (SOM) that maps 24 input colors to a 100x100 grid of neurons. The implementation demonstrates how SOMs can organize and cluster color data based on similarity.

## Problem Statement
Design a Kohonen self-organizing map (SOM) that outputs shades of color mapped over a 100x100 grid of neurons. The training input consists of 24 colors including shades of red, green, blue, yellow, teal, and pink.

## Implementation Details

### Learning Rate
- Time-varying learning rate: α(k) = α₀ * exp(-k/T)
- Where:
  - k = current training epoch (starts with epoch 0)
  - α₀ = 0.8
  - T = Total number of training epochs = 1000

### Input Data
The SOM is trained on 24 sample colors:
- **Red shades**: Red, Dark Red, Crimson, Indian Red, Firebrick, Maroon
- **Green shades**: Green, Lime Green, Forest Green, Dark Green, Olive Green, Sea Green
- **Blue shades**: Blue, Dodger Blue, Royal Blue, Navy Blue, Midnight Blue
- **Other colors**: Teal, Yellow, Gold, Yellow Green, Pale Yellow, Pink, Hot Pink

### Data Processing
- Input RGB values range from 0 to 255
- Data is normalized to range 0 to 1 for training
- Initial weights are randomized and normalized

### Algorithm Implementation
The `KoSelfOrganizingMaps` class implements the core SOM algorithm:

1. **Weight Initialization**: Random weights in 100x100x3 matrix
2. **Best Matching Unit (BMU) Selection**: Find neuron with minimum Euclidean distance to input
3. **Neighborhood Function**: Gaussian neighborhood based on distance from BMU
4. **Weight Update**: Adjust weights using learning rate and neighborhood function
5. **Iterative Training**: Process over multiple epochs

### Key Parameters
- **Sigma (σ)**: Controls neighborhood size, tested with values [1, 10, 30, 50, 70]
- **Epochs**: Training iterations, set to 1000
- **Grid Size**: 100x100 neurons
- **Input Dimension**: 3 (RGB values)

## Results and Analysis

### Impact of Epochs
- Increasing epochs leads to better organized and focused color mapping
- More epochs result in improved clustering and sorting of similar colors

### Impact of Sigma Values
- Higher sigma values reduce color variety in output
- Large sigma can cause multiple input colors to map to single dominant colors
- Information loss occurs with very high sigma values
- Optimal performance observed with sigma = 10 and 1000 epochs

## Dependencies
- NumPy
- Matplotlib

## Usage
The notebook demonstrates the complete workflow:
1. Data preparation and normalization
2. SOM initialization with different sigma values
3. Training over 1000 epochs
4. Visualization of results at different training stages
5. Comparison of different parameter configurations

## Files
- `KSOM.ipynb`: Main implementation notebook containing the complete SOM algorithm and analysis
- `README.md`: This documentation file