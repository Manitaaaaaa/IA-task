ConnectFour/
│
├── connect_four.ipynb
├── environment.yml
└── README.md


# Connect Four AI

## Project Description

This project implements an AI agent for the Connect Four game using the Minimax algorithm and Alpha-Beta Pruning.

The AI evaluates possible moves and selects the best move to improve its chances of winning. Alpha-Beta Pruning makes the search more efficient by eliminating branches that do not need to be explored.

## Requirements

- Python 3.11
- Jupyter Notebook
- Required Python libraries listed in `environment.yml`

## Installation Steps

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Folder

```bash
cd YOUR_REPOSITORY_NAME
```

### 3. Create the Conda Environment

```bash
conda env create -f environment.yml
```

### 4. Activate the Environment

```bash
conda activate YOUR_ENVIRONMENT_NAME
```

Replace `YOUR_ENVIRONMENT_NAME` with the actual environment name specified in `environment.yml`.

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `connect_four.ipynb` to run the project.

## Algorithms Implemented

- Minimax Algorithm
- Alpha-Beta Pruning

## Performance Comparison

The project compares ordinary Minimax and Alpha-Beta Pruning based on:

- Best move selected
- Evaluation score
- Number of nodes visited
- Execution time

## Author

Manita Niraula
