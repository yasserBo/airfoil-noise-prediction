# Airfoil Noise Prediction with Neural Networks

This project predicts the scaled sound pressure level of an airfoil in decibels. It compares constant predictors, Linear Regression, Random Forest, and dense PyTorch neural networks using the same grouped data split.

**Main result:** The two-hidden-layer neural network had the lowest validation RMSE. Random Forest had the lowest RMSE on the held-out test groups, while the neural network produced batch predictions faster in the local benchmark.

## Dataset and split

The [UCI Airfoil Self-Noise dataset](https://archive.ics.uci.edu/dataset/291/airfoil%2Bself-noise) contains 1,503 wind-tunnel measurements. The inputs are frequency, angle of attack, chord length, free-stream velocity, and suction-side displacement thickness.

Measurements with the same combination of angle of attack, chord length, and air speed stay in the same partition. The split uses seed 42. For the neural networks, input and target scaling are fitted on the training partition. Validation selects the checkpoint, and all reported errors are calculated in the original target units.

| Partition | Measurements | Condition groups |
| --- | ---: | ---: |
| Training | 1,038 | 74 |
| Validation | 235 | 16 |
| Test | 230 | 16 |

## Results

The selected neural network used two hidden layers of 32 ReLU neurons each, with the checkpoint from epoch 592. It achieved **2.130 dB validation RMSE**, compared with **2.897 dB** for Random Forest. The ranking changed on the held-out test groups.

| Model | Test MAE (dB) | Test MSE (dB²) | Test RMSE (dB) |
| --- | ---: | ---: | ---: |
| Random Forest | **2.282** | **9.205** | **3.034** |
| Neural Network (32, 32) | 2.548 | 13.145 | 3.626 |
| Linear Regression | 3.834 | 24.344 | 4.934 |
| Training median | 5.329 | 42.013 | 6.482 |
| Training mean | 5.385 | 42.035 | 6.483 |

For a batch of 230 inputs, the neural network took **0.585 ms** and Random Forest took **8.545 ms** in the local benchmark. Both models underestimated several of the loudest measurements. The report discusses this behavior and proposes Random Forest for preliminary screening, with independent measurements needed to validate performance in the intended setting.

## Run the notebook

1. Open the repository folder in VS Code with the **Python** and **Jupyter** extensions installed.
2. Install the recorded dependencies using the Python interpreter you will select as the notebook kernel.

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Download and extract `airfoil_self_noise.dat` from the [UCI dataset page](https://archive.ics.uci.edu/dataset/291/airfoil%2Bself-noise). Place it next to `airfoil_project.ipynb`.
4. Open `airfoil_project.ipynb`, select that Python kernel, and choose **Run All**. The notebook runs the exploration, pipeline checks, training, and evaluation. Timings depend on the machine.

## Repository contents

| Path | Contents |
| --- | --- |
| [airfoil_project.ipynb](airfoil_project.ipynb) | Source code, exploratory plots, sanity checks, model training, and evaluation |
| [requirements.txt](requirements.txt) | Python package versions |
| [results/](results/) | Validation and test metrics, per-condition error analysis, and training timings |
| [figures/](figures/) | Learning curves, measured-versus-predicted plots, and a frequency-response comparison |
| [Airfoil_Noise_Prediction_Report.docx](Airfoil_Noise_Prediction_Report.docx) | Final report, including deployment and monitoring proposal |

## Dataset citation

Brooks, T., Pope, D., & Marcolini, M. (1989). *Airfoil Self-Noise* [Data set]. UCI Machine Learning Repository. [https://doi.org/10.24432/C5VW2C](https://doi.org/10.24432/C5VW2C)
