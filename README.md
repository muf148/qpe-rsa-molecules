# How Quantum Algorithms Break RSA and Simulate Molecules

Slides and notebooks for the lightning lesson by Dr. Muhammad Faryad: one circuit, quantum phase estimation, and two applications of it.

| File | What it is | Open |
|---|---|---|
| `Lightning_Lesson_QPE_RSA_to_Molecules.pdf` | The slides | [View](Lightning_Lesson_QPE_RSA_to_Molecules.pdf) |
| `Notebook_1_Phase_Estimation_and_Factoring_15.ipynb` | Phase estimation, then factoring 15 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/muf148/qpe-rsa-molecules/blob/main/Notebook_1_Phase_Estimation_and_Factoring_15.ipynb) |
| `Notebook_2_Energy_of_H2.ipynb` | The energy of the hydrogen molecule | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/muf148/qpe-rsa-molecules/blob/main/Notebook_2_Energy_of_H2.ipynb) |

## Running the notebooks

- **Google Colab:** click a badge above. The first cell of each notebook installs Qiskit; nothing else is needed.
- **On your own computer:** `pip install -r requirements.txt`, then open the notebooks in VS Code or Jupyter.

Both notebooks run on a simulator. The last part of each is optional: it runs on the IBM processor `ibm_fez` if you have an IBM Quantum account saved, and on a simulator with that machine's noise otherwise. The results of the real runs are saved in the notebooks.

## Going further

The four-week live course *Quantum Algorithms for Molecules and Materials* takes each step of this lesson in full: [maven.com/faryad/qalgos](https://maven.com/faryad/qalgos)

Dr. Muhammad Faryad · [linkedin.com/in/mfaryad](https://www.linkedin.com/in/mfaryad/)
