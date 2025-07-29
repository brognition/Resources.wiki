# Standard Operating Procedures (SOP) for Writing MATLAB Code in Research

This SOP outlines best practices for organizing, writing, and sharing MATLAB code in research environments. These standards support **reproducible science**, smooth **collaboration**, and long-term **project sustainability**.

---

## 1. Project Structure

A well-structured folder system helps you (and others) navigate your project:

```
project-name/
├── code/ # Main MATLAB scripts and functions
├── data/ # Raw and processed data (never overwrite raw!)
├── results/ # Figures, outputs, logs
├── notebooks/ # Live Scripts (.mlx) for exploration & visualization
├── tests/ # Optional test scripts for functions
├── README.md # Overview of the project
├── .gitignore # Files to exclude from version control
└── LICENSE # License information (if public)
```
> **Tip**: Use consistent naming conventions like `analyze_behavior.m`, `preprocess_EEG.m`, or `plot_results.m`.

---

## 2. Code Style and Readability

- **Use meaningful variable and function names**  
  Avoid generic names like `x`, `data2`, or `foo`. Be descriptive but concise.

- **Use functions to modularize code**  
  Break analysis into reusable chunks using `function` files.

- **Add comments generously**  
  Explain not just *what* the code does, but *why* you made certain choices.

  ```matlab
  % Remove trials with artifacts based on threshold
  cleanData = rawData(abs(rawData) < 100);
  ```

- **Use section breaks (%%) to organize scripts**  
  Especially helpful in scripts intended for manual execution or Live Scripts.

- **Use consistent indentation and spacing**  
  MATLAB's built-in formatter helps with this.

---

## 3. Documentation
- Start each script or function with a header comment:

  ```matlab
  % preprocess_EEG.m
  % Description: Bandpass filters EEG and removes artifacts
  % Inputs: raw EEG matrix (channels x time), sampling rate
  % Outputs: cleaned EEG matrix
  ```
- Include a top-level README.md that explains:

  - Project goals
  - Software requirements (MATLAB version, toolboxes)
  - How to run the analysis
  - How the files are organized

---

## 4. Reproducibility
- **Avoid hard-coded file paths**  
  Use fullfile() and relative paths whenever possible.

- **Set random seeds for simulations or stochastic processes:**

  ```matlab
  rng(42); % for reproducibility
  ```
- **Don’t overwrite raw data** 
  Always save processed data to a separate directory or filename.

- **Version outputs** if they may change during revisions (e.g., results_v1.mat, fig1_revB.png).

---

## 5. Testing and Validation
- Include sanity checks in your code to verify shapes, units, or assumptions:

  ```matlab
  assert(size(data, 2) == 64, 'Expected 64 EEG channels.');
  ```
- Create minimal test scripts or datasets to check that core functions work.

--- 

## 6. Environment and Dependencies
- Note any required MATLAB toolboxes in your README.
- List any dependencies, e.g., FieldTrip, EEGLAB, Psychtoolbox, or custom libraries.
- If you use third-party code, include:
  - License file (if available)
  - A note of the source (e.g., link to repository or DOI)

---

## 7. Final Checklist Before Sharing
- [ ] Code runs from start to finish without errors.
- [ ] All scripts are modular, readable, and commented.
- [ ] README explains how to run the code and what to expect.
- [ ] Raw data is excluded from version control or clearly marked.
- [ ] Results and figures can be regenerated from scripts.
- [ ] Dependencies and toolboxes are listed.
- [ ] GitHub repository has a clear license and citation info (if public).

---