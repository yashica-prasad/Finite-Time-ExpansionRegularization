### Finite-Time Expansion Regularization for Robust Handwritten Digit Classification

**Yashica Prasad**

#### Executive summary

This project investigates whether a model can learn more reliably from corrupted training data when its training procedure penalizes the short-term divergence of nearby parameter settings. I will compare two identical multilayer perceptrons on the scikit-learn Digits dataset. One will train with standard cross-entropy and the other will add a finite-time expansion penalty. The first experiment uses clean training labels and a controlled amount of random label noise. Initial exploratory data analysis is complete. Model training and robustness results are pending.

#### Rationale

Training labels can be wrong because of annotation errors or deliberate tampering. When mislabeled examples change an optimizer’s updates, their effects can accumulate over successive training steps. A penalty that discourages nearby parameter settings from pulling apart could make some of those effects less persistent. The practical question is whether that stability translates into better predictions on clean examples, and whether it comes at a cost when the training labels are clean.

This question grew out of my prior work on feature and structure poisoning. Here I study a defense aimed at the training dynamics of a standard classifier. Prior graph-poisoning research

#### Research Question

Does penalizing finite-time expansion during training reduce the drop in held-out accuracy caused by random training-label corruption while preserving accuracy when training labels are clean?

My hypothesis is that the penalty to reduce measured expansion will make the model more resilient to poisoned/low quality datasets. I will test whether the regularized model also loses less accuracy under label noise, which is a separate empirical question. This controlled pilot is the first step toward the broader question of resistance to adaptive data poisoning.

#### Data Sources

I use the public Digits dataset bundled with scikit-learn and load it with sklearn.datasets.load_digits(). The bundled sample is the original UCI Optical Recognition of Handwritten Digits test set. Each example is an 8 × 8 image represented by 64 pixel intensities from 0 to 16, with a label from 0 through 9. scikit-learn Digits documentation · UCI dataset

For this experiment, I created a new sample-level stratified split of the bundled data with seed 42. The split contains 1,077 training, 360 validation, and 360 test examples. All three splits contain all ten classes. I will scale pixel values by dividing by 16 and keep validation and test labels clean in every condition.

#### Methodology

1. Train two versions of the same classifier. Both models use a small PyTorch MLP, cross-entropy, and minibatch stochastic gradient descent. For each paired run, use the same initial weights, training examples, minibatch order, learning rate, and epoch budget. Only the training objective changes.
2. Measure and penalize finite-time expansion. Start two training trajectories from the current weights and a slightly perturbed copy. Advance both for three SGD steps using the same minibatches. Divide the ending distance between their parameter vectors by the starting distance. A ratio greater than 1 means the parameter settings moved farther apart. Add a weighted penalty to cross-entropy based on the squared amount by which this ratio exceeds 1. The baseline sets the penalty weight to zero. Use the clean validation split to choose the regularization weight.
3. Compare clean and noisy training. Run both model variants with original labels and with 10% random training-label corruption. Within each seed, use the same corrupted examples and labels for both variants. This creates four directly comparable conditions.
4. Evaluate stability and predictive performance. Measure expansion for both models using the same procedure at matching training checkpoints. Report accuracy on the untouched test set for all four conditions and the percentage-point drop from clean to noisy training for each model. Compare the two clean-training scores to quantify any accuracy cost. Start with a pilot run, then repeat across matched seeds and summarize the variation.

#### Results

What did your research find?

#### Next steps

What suggestions do you have for next steps?

#### Outline of project

- [Link to notebook 1– Exploratory Data Analysis](EDA.ipynb)
- [Link to notebook 2]()
- [Link to notebook 3]()

##### Contact and Further Information
