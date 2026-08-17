FMT-XAI: Privacy-Preserving Federated Multimodal Neuroimaging with Explainable AI

FMT-XAI is a research framework for privacy-preserving federated multimodal neuroimaging analysis using structural MRI and resting-state fMRI. The repository combines deep-learning-based modality-specific feature extraction, multimodal fusion, federated learning, CKKS homomorphic encryption, and SHAP-based explainability.

Research purpose: This repository is intended for academic and experimental use. It is not a clinically validated diagnostic system.

Overview

The framework is designed to classify subjects using complementary MRI and fMRI information while keeping raw neuroimaging data at the client side in a federated-learning setting.

Main pipeline

Structural MRI ──► MRI Encoder ──┐
                                 ├──► Multimodal Fusion ──► Classifier
Resting-state fMRI ─► fMRI Encoder ─┘
                                      │
                                      ▼
                              Local Model Training
                                      │
                                      ▼
                            CKKS Secure Aggregation
                                      │
                                      ▼
                                Global Model
                                      │
                                      ▼
                              SHAP Explainability

Key Features

Multimodal structural MRI and resting-state fMRI learning

MRI-only and multimodal model configurations

Federated learning with simulated clients

FedAvg-based model aggregation

CKKS homomorphic encryption for secure model-update aggregation

SHAP global and subject-level explanations

Accuracy, precision, recall, F1-score and ROC-AUC evaluation

Confusion-matrix and ROC-curve visualization

Pretrained model checkpoints

Repository Structure

FMT-XAI/
├── check points/
│   ├── best_fmt_model.pth
│   └── best_mri_only_model.pth
│
├── evaluation/
│   ├── Confusionmatrix.py
│   ├── evaluate.py
│   ├── metrics.py
│   ├── plot_results.py
│   └── roc_plot.py
│
├── explainability/
│   ├── shap_summary_fmt.py
│   └── shap_waterfall_fmt.py
│
├── federated/
│   ├── client.py
│   ├── dataset_partition.py
│   ├── fedavg.py
│   ├── secure_aggregator.py
│   ├── secure_fedavg.py
│   ├── server.py
│   ├── simulation.py
│   └── utils.py
│
├── models/
│   ├── classifier.py
│   ├── encoder.py
│   ├── fmri_encoder.py
│   ├── fmri_only_model.py
│   ├── mri_only_model.py
│   ├── multimodal_model.py
│   └── transformer.py
│
├── privacy/
│   ├── chunking.py
│   ├── encryptor.py
│   ├── he_context.py
│   ├── he_encryption.py
│   ├── model_encryptor.py
│   └── serializer.py
│
├── dataset_diagnostics.py
├── processed_dataset.py
├── train.py
├── requirements.txt
└── README.md

Dataset

The code is intended for multimodal neuroimaging experiments using the ABIDE/ABIDE II dataset or a compatible structural-MRI/resting-state-fMRI dataset.

The training pipeline uses processed .pt samples. The expected sample format is conceptually:

{
    "mri": mri_data,
    "fmri": fmri_data,
    "label": label
}

The dataset paths are configured in the relevant Python scripts. Before running the experiments, update the paths to match your local dataset organization.

Data privacy

Do not upload raw MRI/fMRI data, subject identifiers, or other restricted research data to this GitHub repository. Keep such data in an approved local or institutional storage location.

Installation

Python 3.10+ is recommended.

Create and activate a virtual environment:

Windows

python -m venv venv
venv\Scripts\activate

Linux/macOS

python3 -m venv venv
source venv/bin/activate

Install dependencies:

pip install -r requirements.txt

Training

The main training script is:

train.py

Run:

python train.py

Before training, verify the dataset path, checkpoint path, device configuration, and other experiment parameters in train.py.

The training implementation includes standard deep-learning components such as an optimizer, validation, model checkpointing and early stopping.

Federated Learning

Federated-learning components are located in the federated/ directory.

The general workflow is:

                 Global Model
                      │
          ┌───────────┼───────────┐
          ▼           ▼           ▼
       Client 1    Client 2    Client N
          │           │           │
       Local Data  Local Data  Local Data
          │           │           │
       Local Train Local Train Local Train
          │           │           │
          └───────────┼───────────┘
                      ▼
                 Aggregation
                      │
                      ▼
                 Global Model

Important modules include:

client.py – client-side training logic

server.py – server-side coordination

fedavg.py – federated averaging

dataset_partition.py – client data partitioning

simulation.py – federated simulation

secure_fedavg.py – secure aggregation workflow

secure_aggregator.py – encrypted aggregation support

Privacy-Preserving Aggregation

The privacy components are located in privacy/.

The implementation uses CKKS homomorphic encryption through TenSEAL to support encrypted model-update operations.

Relevant modules include:

privacy/
├── he_context.py
├── he_encryption.py
├── encryptor.py
├── model_encryptor.py
├── chunking.py
└── serializer.py

The conceptual workflow is:

Client Model Update
        │
        ▼
   Parameter Chunking
        │
        ▼
   CKKS Encryption
        │
        ▼
Encrypted Model Update
        │
        ▼
 Secure Aggregation
        │
        ▼
 Global Model Update

CKKS protects model-update values during supported encrypted operations; it does not automatically guarantee complete privacy against every possible attack. A full privacy evaluation should consider threats such as membership inference, model inversion, malicious clients and server compromise.

Explainable AI

FMT-XAI includes SHAP-based explainability scripts in explainability/.

Global SHAP explanation

Run:

python explainability/shap_summary_fmt.py

This produces a global feature-importance analysis for the multimodal model.

Subject-level SHAP explanation

Run:

python explainability/shap_waterfall_fmt.py --subject-index 0

The waterfall explanation shows how individual learned features contribute to a particular prediction.

Before running SHAP scripts, update the dataset and model-checkpoint paths where required.

Evaluation

Evaluation scripts are available in evaluation/.

Supported analyses include:

Accuracy

Precision

Recall

F1-score

ROC-AUC

Confusion matrix

ROC curve

Training/evaluation plots

Example:

python evaluation/evaluate.py

The exact dataset and checkpoint paths should be configured in the evaluation script before execution.

Model Checkpoints

Pretrained checkpoints included with the project are stored under:

check points/
├── best_fmt_model.pth
└── best_mri_only_model.pth

These files can be used for evaluation and explainability experiments, subject to compatibility with the current model and dataset configuration.

Reproducibility

For reproducible experiments, record:

Dataset version and preprocessing procedure

Train/validation/test subject split

Federated client partition

Random seed

Model architecture and hyperparameters

Number of federated communication rounds

Software and package versions

Model checkpoints

Evaluation metrics

SHAP configuration and generated results

Important Implementation Notes

The repository contains both a transformer.py module and a multimodal model implementation. The README therefore describes the repository at the framework level rather than claiming that every experiment necessarily uses the Transformer module.

The current project also contains different dataset-loading interfaces across scripts. If a script reports an import or path error, verify that its dataset loader and configured paths match the files included in the repository.

Requirements

The required Python packages are listed in requirements.txt. The project uses packages including:

PyTorch

NumPy

Pandas

SciPy

scikit-learn

NiBabel

Flower

TenSEAL

SHAP

Matplotlib

Install them using:

pip install -r requirements.txt

Research Applications

The framework can be used to investigate:

Multimodal neuroimaging classification

Federated learning for sensitive medical data

Privacy-preserving model aggregation

Secure collaborative learning

Explainable AI for multimodal deep learning

Comparison of centralized and federated learning

MRI-only versus multimodal learning

Privacy/utility trade-offs

Limitations

This repository is a research implementation and has limitations:

Federated learning is implemented primarily as a simulation rather than a deployment across independent hospitals or institutions.

CKKS encryption introduces computational and communication overhead.

External clinical validation is not provided.

Dataset paths require local configuration.

Raw clinical/neuroimaging data are not included.

Results may depend on preprocessing, subject split, hardware and software versions.

Ethical and Clinical Disclaimer

This project is intended for research and educational purposes only. The models are not clinically validated and must not be used as a standalone diagnostic tool or for patient-care decisions.

Any use of ABIDE/ABIDE II or other human-subject data must comply with the applicable dataset terms, institutional approvals, ethical requirements and privacy regulations.

Citation

If you use this repository in academic work, please cite the associated publication when available:

Velliangiri S. et al.
FMT-XAI: Privacy-Preserving Federated Multimodal Neuroimaging with Explainable AI.
[Publication details to be added]

License

Add the appropriate license before public release. If this repository is intended for institutional or research-only use, specify the applicable terms here.

Contact

For research-related questions, please use the contact information associated with the project/repository.
