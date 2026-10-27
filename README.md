# FR-Net-Based Fetal ECG R-Peak Detection and Segmentation

**Find the fetal heartbeat in ECG recorded from the mother's abdomen.**

Fetal heart monitoring from the mother's abdomen is hard because the mother's own heartbeat and noise dominate the signal. This project filters the raw abdominal ECG and uses an FR-Net CNN-Transformer model in PyTorch to locate each fetal R-peak, the point that marks one fetal heartbeat.

## Overview

Fetal electrocardiography (fECG) is used to study the electrical activity of a fetal heart. Detecting fetal R-peaks from abdominal ECG recordings is challenging because the signals may contain maternal ECG components, noise, and other artifacts.

This project explores a deep learning pipeline for fetal R-peak detection and segmentation using ECG preprocessing, signal filtering, dataset handling, and PyTorch-based modeling.

The repository includes a Python implementation, a Jupyter Notebook, ECG recordings in EDF format, and a QRS annotation file.

## Objectives

- Process abdominal ECG signals for fetal ECG analysis.
- Apply preprocessing and filtering techniques to prepare signals.
- Explore CNN and Transformer-based learning for ECG signal analysis.
- Detect fetal R-peak locations from abdominal ECG signals.
- Support signal segmentation and performance evaluation.
- Explore deep learning applications in biomedical signal processing.

## Key Features

- **ECG signal processing:** Prepare abdominal ECG recordings for analysis.
- **Signal filtering:** Reduce noise and unwanted signal components.
- **Deep learning:** Use PyTorch for model development.
- **CNN–Transformer approach:** Learn local signal patterns and relationships across signal sequences.
- **R-peak detection:** Identify fetal cardiac peak locations.
- **Segmentation:** Analyze relevant signal regions.
- **Performance evaluation:** Support quantitative assessment using appropriate metrics.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming language | Python |
| Deep learning | PyTorch |
| Signal processing | NumPy, SciPy |
| Data visualization | Matplotlib |
| Development environment | Jupyter Notebook, VS Code |
| ECG data format | EDF |
| Annotation format | QRS annotation files |

The exact packages required depend on the imports used in the Python script and notebook.

## End-to-End Workflow

The following workflow describes the intended process from raw ECG recordings to R-peak predictions and evaluation.

```mermaid
flowchart TD
    A["Abdominal ECG Recordings (.edf)"] --> B["Data Loading"]
    B --> C["Signal Preprocessing"]
    C --> D["Signal Filtering"]
    D --> E["Windowing and Normalization"]
    E --> F["FR-Net Model"]
    F --> G["CNN Feature Extraction"]
    G --> H["Transformer-Based Learning"]
    H --> I["Fetal R-Peak Detection"]
    I --> J["Segmentation / Peak Locations"]
    J --> K["Compare with Reference QRS Annotations"]
    K --> L["Performance Evaluation"]
    L --> M["Sensitivity, PPV, F1-score and Timing Error"]
```

*Note: This diagram represents the intended pipeline. Verify each stage against the actual implementation before describing it as fully implemented.*

### Step 1: Data Loading

The pipeline starts with abdominal ECG recordings stored in EDF format.

- Load ECG recordings from the dataset.
- Read the relevant signal channels.
- Load QRS annotation files where available.
- Prepare the data for preprocessing and evaluation.

### Step 2: Signal Preprocessing

Raw ECG signals may contain noise, artifacts, and variations in signal amplitude. Preprocessing prepares the signals for further analysis.

Depending on the implementation, this stage may include:

- Handling invalid or missing values.
- Selecting relevant ECG channels.
- Resampling the signal.
- Normalizing signal amplitudes.

### Step 3: Signal Filtering

Filtering helps reduce unwanted frequency components and noise that can affect fetal ECG analysis.

The selected filter types and frequency ranges should be documented according to the actual implementation.

### Step 4: Windowing and Normalization

The processed signals may be divided into fixed-length windows to provide consistent model inputs. Normalization can help manage differences in signal amplitude.

Window size, overlap, and normalization settings should match the implementation.

### Step 5: FR-Net Model

The project explores a CNN–Transformer-based approach.

- **CNN:** Learns local patterns and features from ECG signals.
- **Transformer:** Learns relationships across elements of the input sequence.
- **Combined model:** Uses learned features to support fetal R-peak detection and segmentation.

The exact model architecture and prediction format should be confirmed from the model code.

### Step 6: Fetal R-Peak Detection

The model output is processed to identify predicted fetal R-peak locations. Depending on the implementation, this may involve selecting peaks from a prediction sequence or identifying positive regions in a segmentation output.

### Step 7: Segmentation

The output is used to identify relevant signal regions or peak locations for analysis and comparison with reference annotations.

### Step 8: Evaluation

Predicted R-peaks are compared with reference QRS annotations using an explicitly defined matching tolerance.

The evaluation stage can report sensitivity, positive predictive value, F1-score, and timing error, provided these metrics are implemented and calculated correctly.

## Repository Structure

```text
FR-Net-Based-Fetal-ECG-fECG-R-Peak-Detection-and-Segmentation/
│
├── Fetal_ecg.ipynb
├── fetal_ecg.py
├── r01.edf
├── r01.edf.qrs
├── r04.edf
├── r07.edf
├── r08.edf
└── r10.edf
```

| File | Description |
|---|---|
| `Fetal_ecg.ipynb` | Jupyter Notebook for exploring and running the project workflow. |
| `fetal_ecg.py` | Python implementation of the fetal ECG pipeline. |
| `r01.edf` | ECG recording in EDF format. |
| `r01.edf.qrs` | QRS annotation file associated with the `r01.edf` recording. |
| `r04.edf`, `r07.edf`, `r08.edf`, `r10.edf` | Additional ECG recordings. |

## Getting Started

### Prerequisites

Install the following software:

- Python 3.10 or a compatible version supported by your code.
- Git.
- Jupyter Notebook or Visual Studio Code.
- Required Python dependencies.

### 1. Clone the Repository

```bash
git clone https://github.com/Satya1729-bil/FR-Net-Based-Fetal-ECG-fECG-R-Peak-Detection-and-Segmentation.git

cd FR-Net-Based-Fetal-ECG-fECG-R-Peak-Detection-and-Segmentation
```

### 2. Create a Virtual Environment

**Windows — PowerShell**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies

Install the packages used by your implementation. Common dependencies for this type of project include:

```bash
pip install numpy scipy matplotlib pandas torch jupyter wfdb pyedflib
```

Review the imports in `fetal_ecg.py` and `Fetal_ecg.ipynb` to confirm the required packages. The command above is a starting point, not a verified dependency list.

### 4. Run the Jupyter Notebook

```bash
jupyter notebook Fetal_ecg.ipynb
```

Open the notebook in your browser and execute the cells in order.

You can also open the repository in VS Code and run the notebook interactively.

### 5. Run the Python Script

```bash
python fetal_ecg.py
```

Make sure the required datasets, dependencies, and configuration are available before running the script.

## Evaluation Metrics

The following metrics are commonly useful for evaluating R-peak detection.

### Sensitivity

Measures the proportion of reference R-peaks correctly detected.

\[
\text{Sensitivity} = \frac{TP}{TP + FN}
\]

### Positive Predictive Value (PPV)

Measures the proportion of predicted peaks that match reference peaks.

\[
\text{PPV} = \frac{TP}{TP + FP}
\]

### F1-Score

Combines sensitivity and PPV into a single metric.

\[
F1 = 2 \times \frac{\text{Sensitivity} \times \text{PPV}}{\text{Sensitivity} + \text{PPV}}
\]

### Mean Absolute Error (MAE)

Can measure the average timing difference between matched predicted and reference peaks, provided the matching procedure and units are defined.

Where:

- `TP` = correctly detected peaks.
- `FP` = predicted peaks that do not match a reference peak.
- `FN` = reference peaks that were missed.

These metrics should be reported only after running and validating the evaluation pipeline. No numerical performance results are claimed in this README.

## Expected Outputs

Depending on the implemented pipeline, the project may produce:

- Preprocessed ECG signals.
- Predicted fetal R-peak locations.
- Segmentation or peak-detection visualizations.
- Comparisons between predictions and reference annotations.
- Quantitative evaluation metrics.

Confirm the actual output files and visualizations by running the code.

## Applications

Potential research applications include:

- Fetal ECG signal analysis.
- Biomedical signal processing.
- Automated cardiac event detection research.
- Deep learning for physiological time-series data.
- Research into fetal heart-rate analysis.

This project is intended for research and educational purposes and is not a clinically validated diagnostic system.

## Future Improvements

- Add a reproducible training and evaluation pipeline.
- Document the model architecture and preprocessing parameters.
- Add a `requirements.txt` with tested dependency versions.
- Include visualizations comparing predicted and reference R-peaks.
- Report validated evaluation results.
- Add automated tests and a continuous integration workflow.
- Document dataset provenance, citation requirements, and usage permissions.

## Author

**Venkata Satyanarayana Gudala**

- GitHub: [@Satya1729-bil](https://github.com/Satya1729-bil)
- LinkedIn: [Venkata Satyanarayana Gudala](https://www.linkedin.com/in/venkata-satyanarayana-gudala-405053259/)

## Disclaimer

This repository is intended for educational and research purposes only. It does not provide medical advice and must not be used as a substitute for professional medical evaluation or clinical decision-making.

## License

A license has not been specified in this README. Add a `LICENSE` file if you intend to grant others permission to use, modify, or distribute the code. Dataset files may have separate usage restrictions.
