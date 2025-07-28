# Standard Operating Procedures (SOP) for Writing Python Code in Research

This document outlines best practices for writing Python code in research environments. Following these guidelines helps ensure your code is **readable, shareable, and reproducible**, even months or years after it's written.

---

## 1. Project Structure

Organize your project directory with clear separation of code, data, and documentation:
```
project-name/  
├── data/ # Raw or processed data (never overwrite raw!)  
├── notebooks/ # Jupyter notebooks for exploration  
├── src/ # Python source code (.py files)  
├── results/ # Outputs: figures, tables, logs  
├── environment.yml # or requirements.txt for dependencies  
├── README.md # Project overview  
└── LICENSE # License info if public  
```

## 2. Code Style and Formatting

- Follow [PEP 8](https://peps.python.org/pep-0008/) – the official Python style guide.
- Use 4 spaces for indentation.
- Limit lines to 79 characters.
- Name variables clearly and consistently:
  ```python
  # Good
  reaction_time = 532
  eeg_data = load_data('eeg_subject01.csv')

  # Bad
  rt = 532
  x = load_data('eeg_subject01.csv')
  ```
- use **docstrings** for functions:
   ``` python
   def clean_signal(signal, fs):
       """
       Bandpass filters the signal between 1 and 40 Hz.

       Parameters:
       -----------
           signal : array
               The input time-series data.
           fs : int
               Sampling frequency in Hz.

       Returns:
       --------
           cleaned_signal : array
               The filtered signal.
       """
   ```
- see [numpy docs style guide](https://numpydoc.readthedocs.io/en/latest/format.html#short-summary) for more on code documentation

---

## 3. Logging and Print Statements

- Use the logging module instead of print() for important information:

   ``` python
   import logging
   logging.basicConfig(level=logging.INFO)
   logging.info("Starting EEG preprocessing...")
   ```

---

## 4. Dependencies and Environments
- Create an environment file to document your packages:

    ``` bash
    # Using conda
    conda env export > environment.yml

    # Using pip
    pip freeze > requirements.txt
    ```
- Avoid using system-wide packages. Use `venv` or `conda` for isolation.

---

## 5. Notebooks for Exploration, Scripts for Pipelines
- Use Jupyter notebooks for early data exploration and figures.  
- Move analysis and reusable logic into .py scripts in the src/ folder.  
- Keep notebooks clean: restart kernel and run all cells before sharing.

---

## 6. Reproducibility
- Set random seeds when using anything stochastic:

    ```python
    import numpy as np
    np.random.seed(42)
    ```
- Comment why you did something, not just how:
    ```python
    # Drop trials with artifacts (defined as peak-to-peak > 100 µV)
    clean_trials = trials[peak2peak < 100]
    ```
- Save intermediate outputs and analysis states, not just final results.

---

## 7. Version Control
- Use Git for version control.
- Commit small, meaningful changes with descriptive messages.
- Never commit large data files—use .gitignore to exclude them.
- Tag versions that correspond to figures or publications.

---

## 8. Documentation
- Every project should have a README.md describing:
- What the project does
- How to run the code
- Dependencies
- Contact information or authorship
- Include a LICENSE file if the code will be shared.

---

## 9. Final Checklist Before Sharing
- [ ] All scripts are executable and documented
- [ ] Code is organized and modular
- [ ] Dependencies are listed
- [ ] README.md explains the project
- [ ] Data is either included (if small) or linked with instructions
- [ ] Results are reproducible from code and instructions

---