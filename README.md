# experimento-mutrose-toolkit

## Repository Structure

```text
.
├── Formulário de resposta do experimento(Sheet1).csv
├── README.md
├── mutrose-vscode-experiment-a/
│   ├── mutrose-vscode-0.4.9.vsix
│   ├── roteiro_experimento_A.pdf
│   └── workspaces/
│       ├── MutroseMissionDecomposer
│       ├── teste_1/
│       │   ├── configuration/
│       │   ├── gm/
│       │   ├── hddl/
│       │   ├── knowledge/
│       │   └── output/
│       └── teste_2/
│           ├── 1_extension/
│           │   ├── .vscode/
│           │   ├── configuration/
│           │   ├── gm/
│           │   ├── hddl/
│           │   ├── knowledge/
│           │   └── output/
│           └── 2_pistar/
│               ├── configuration/
│               ├── gm/
│               ├── hddl/
│               ├── knowledge/
│               └── output/
└── mutrose-vscode-experiment-b/
    ├── mutrose-vscode-0.4.9.vsix
    ├── roteiro_experimento_B.pdf
    └── workspace/
        ├── MutroseMissionDecomposer
        ├── teste_1/
        │   ├── configuration/
        │   ├── gm/
        │   ├── hddl/
        │   ├── knowledge/
        │   └── output/
        └── teste_2/
            ├── 1_extension/
            └── 2_pistar/
```

### Top-Level Files and Directories

- **`Formulário de resposta do experimento(Sheet1).csv`**: Participant responses collected from the experiment comparing `mutrose-vscode` and `piStar` across replication packages A and B.
- **`mutrose-vscode-experiment-a/`**: Replication package for Experiment Group A.
- **`mutrose-vscode-experiment-b/`**: Replication package for Experiment Group B.

### Replication Package Contents (`mutrose-vscode-experiment-a/` and `mutrose-vscode-experiment-b/`)

Each experiment package contains:

- **`mutrose-vscode-0.4.9.vsix`**: Installable VS Code extension package (`mutrose-vscode` v0.4.9) used in the experiment.
- **`roteiro_experimento_A.pdf` / `roteiro_experimento_B.pdf`**: Experiment guide and instructions for the respective group (A or B).
- **`workspaces/` (Group A) / `workspace/` (Group B)**: Working directories containing the tools and task setups:
  - **`MutroseMissionDecomposer`**: Executable binary for decomposing goal models into mission plans.
  - **`teste_1/`**: Workspace for Part 1 of the experiment, containing `configuration/`, `gm/` (goal models), `hddl/`, `knowledge/`, and `output/`.
  - **`teste_2/`**: Workspace for Part 2 of the experiment, split into:
    - **`1_extension/`**: Task setup for debugging/modeling with the `mutrose-vscode` extension (including `.vscode/`, `configuration/`, `gm/`, `hddl/`, `knowledge/`, and `output/`).
    - **`2_pistar/`**: Task setup for debugging/modeling with `piStar` (including `configuration/`, `gm/`, `hddl/`, `knowledge/`, and `output/`).
