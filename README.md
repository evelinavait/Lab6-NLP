# Lab6-NLP
Laboratory exercise No. 6 for the course "Natural Language and Speech Signal Processing"

This lab introduces character-level text generation. It focuses on training a sequence model to predict the next character in a text sequence and using the trained model to generate new text one character at a time.

## Objectives

- Understand character-level text encoding and sequence preparation.
- Build and train a neural network for next-character prediction.
- Generate text by repeatedly sampling or selecting predicted characters.
- Observe how model settings and sampling choices affect generated output.

## Notebook

Open and run `Lab_6_EV.ipynb` in Jupyter Notebook, JupyterLab, or VS Code.

## Requirements

The notebook may require a Python environment with common Jupyter and machine learning packages installed.
- Python 3
- Jupyter Notebook or JupyterLab
- NumPy
- NLTK
- Keras
- TensorFlow
- Matplotlib

Install packages only as needed from the imports used in the notebook:

```bash
pip install jupyter numpy nltk keras tensorflow matplotlib
```

A GPU is optional. CPU execution is sufficient for a small corpus or a quick training run, although a GPU can reduce training time.

## Getting Started

1. Clone or download this repository.
2. Place `Lab_6_EV.ipynb` in the project directory.
3. Create and activate a Python virtual environment.
4. Install the required packages.
5. Start Jupyter or open the notebook in VS Code:

   ```bash
   jupyter notebook
   ```
6. Run the notebook cells from top to bottom.

## Workflow

The notebook follows a workflow:

1. Import the required libraries.
2. Load a text corpus.
3. Create character-to-index and index-to-character mappings.
4. Convert the text into model input and target sequences.
5. Define the character-generation model.
6. Train the model on the prepared sequences.
7. Generate text from a seed or starting sequence.
8. Adjust generation settings and compare the results.
