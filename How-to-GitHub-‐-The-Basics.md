GitHub isn't just for software developers—it’s a powerful tool for **collaboration, version control, transparency, and reproducibility** in scientific research. Whether you're managing behavioral experiments, analyzing EEG data, or writing manuscripts, GitHub can streamline your workflow and make it easier to collaborate with colleagues.

---

## ✅ Why Use GitHub in Psychology Research?

- **Version Control**  
  Track changes to code, data analysis scripts, or even manuscripts over time—never lose work again.

- **Collaboration**  
  Work seamlessly with collaborators around the world. Everyone can contribute to the same codebase or document without emailing back-and-forth.

- **Reproducibility**  
  Share your full analysis pipeline (code, data, documentation) to support open science practices.

- **Documentation**  
  Use README files, wikis, and issues to document your project, experimental protocols, or analysis decisions.

- **Backup**  
  Your work is stored in the cloud and backed up in GitHub’s version history.

## 🚀 Step 1: Getting Started

1. Go to [https://github.com](https://github.com) and **sign in** or **create an account**.
2. Ask a lab member to add you to the Brognition Organization. Right now, Sydney has permission to do this. 

## 🎨 Step 2: Create a New Project Repository

1. Name your repository (e.g., `EEG-attention-study`).
2. (Optional) Add a description and choose **public** or **private**.
3. Check **"Initialize this repository with a README"** if you want a starting file.
4. Click **"Create repository"**.

## 💻 Step 3: Clone the Repository to Your Computer

1. Go to your new repository on GitHub.
2. Click the green **"Code"** button and copy the HTTPS link.
3. Open your terminal and run:

   ```bash
   cd <path/to/project/folder>      # navigate to where you want your repositiory stored locally (e.g. /Users/me/Projects/)
   git clone https://github.com/your-username/EEG-attention-study.git
   ```
4. A folder with repo contents will appear on your machine

---

## ✍️ Step 4: Make Changes and Track Them

After editing files (e.g. `.py`, `.R`, `.ipynb`, `.md`, etc.):
1. Check what's changed: 
   ```bash
   git status 
   ```
2. Stage your changes:
   ```bash
   git add filename     # for a specific file 
   git add .            # for all changes
   ```
3. Commit with a descriptive message:
   ```bash
   git commit -m "Add EEG preprocessing script" 
   ```
4. Push changes to Github:
   ```bash
   git push 
   ```
## 🔄 Step 5: Pull Updates from Collaborators

If others have made changes to the repository: 
   ```bash
   git pull
   ```
This fetches and merges updates from Github to your local folder:

---

## 🧩 Bonus Tips

- **README.md**
   Use this file to describe your project, research questions, and file structure. A well-written README helps collaborators and future-you understand the purpose and layout of the repository.

- **.gitignore**  
  Add a `.gitignore` file to exclude files or folders from version control (e.g., raw data, large files, temporary outputs). Example entries:

   ```
   *.csv
   *.DS_Store
   /data/
   ```
- **Branches**  
Use branches to safely test new ideas or edits without affecting the main project. For example:

```bash
git checkout -b new-analysis
```

When done, you can merge your branch into the main branch via a pull request of GitHub or using Git commands.
- GitHub Issues & Pull Requests
   These features let you assign tasks, ask questions, and propose changes. They're especially useful for collaborations between labs.

---

## 🔁 Summary Git Workflow
```bash
# 1. Clone (only once):
git clone <repo-url>

# 2. Make your changes

# 3. Stage them:
git add .

# 4. Commit:
git commit -m "Descriptive message"

# 5. Push to GitHub:
git push

# 6. Pull updates from collaborators:
git pull
```

## 🙌 Ready to Reproducibly Collaborate!

GitHub makes your psychology research more transparent, collaborative, and future-proof. Once you're comfortable with the basics, you can explore:

- GitHub Pages (for hosting documentation or interactive websites)

- R or Python integration with RStudio and Jupyter

- Continuous integration and automated testing

- Sharing preregistrations, notebooks, and datasets

