
# AcademicPredict - Student Performance Prediction using Random Forest

Predicting student academic performance using a machine learning approach. This project leverages the **Random Forest Classifier** to analyze student data and predict academic outcomes based on various factors such as grades, lifestyle, and social background.


## Table of Contents

- [Project Overview](#project-overview)
- [Dataset Description](#dataset-description)
- [Technologies Used](#technologies-used)
- [Machine Learning Pipeline](#machine-learning-pipeline)
- [How to Run](#how-to-run)
- [Model Evaluation](#model-evaluation)
- [Results](#results)
- [Future Work](#future-work)
- [License](#license)
- [Contact](#contact)



## Project Overview

Academic performance prediction can help educators identify students who may need additional support. In this project, we build a Random Forest classification model to classify whether a student is likely to have a good or poor performance based on their demographic and academic features.



## Dataset Description

> Replace this with your own dataset description or link.

- **Source**: [Student Performance Dataset](https://www.kaggle.com/datasets/spscientist/students-performance-in-exams)
- **Attributes**: Gender, Age, Study Time, Failures, Family Support, Internet Access, Absences, G1, G2, G3, etc.
- **Target Variable**: Final Grade or Performance Label (Pass / Fail)

---

## Technologies Used

- **Language**: Python
- **Environment**: Jupyter Notebook
- **Libraries**:
  - `pandas`, `numpy` for data manipulation
  - `matplotlib`, `seaborn` for visualization
  - `scikit-learn` for machine learning and model evaluation


## Machine Learning Pipeline

1. **Data Preprocessing**
   - Handling missing values
   - Label encoding categorical variables
   - Feature scaling (if needed)

2. **Feature Selection**
   - Correlation analysis
   - Feature importance from Random Forest

3. **Model Building**
   - Splitting dataset into train/test
   - Applying Random Forest Classifier
   - Hyperparameter tuning (optional)

4. **Evaluation**
   - Confusion Matrix
   - Classification Report
   - Accuracy, Precision, Recall, F1-Score

---

## How to Run

### 🔧 Prerequisites

Install Python 3.12 and Jupyter Notebook.

###  Clone this Repository

```bash
git clone https://github.com/RAVINDRAN-S/Students-Performance-Prediction---Random-Forest
cd Students-Performance-Prediction---Random-Forest
```
### Install Dependencies
```bash

pip install pandas numpy matplotlib seaborn scikit-learn
```
###  Run the Notebook
```bash

jupyter notebook "Student Performance Prediction - Random Forest.ipynb"
```
## Model Evaluation
- Metric	Score
- Accuracy	0.995
- Precision	1.00
- Recall	0.96
- F1-Score	0.98



## Results
- The Random Forest model provided a strong accuracy score of ~87%, outperforming other basic models.

- Key influential features: G1, G2, studytime, failures, and absences.


## License
This project is licensed under the MIT License.


#### 🔗 [LinkedIn](https://www.kaggle.com/datasets/spscientist/students-performance-in-exams)

<!-- about-the-author:start -->

<br />

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=120&section=header&text=About%20the%20Author&fontSize=30&fontColor=ffffff&fontAlignY=65&animation=fadeIn" width="100%" alt="About the Author" />

<a href="https://github.com/ravindran-dev">
  <img src="https://avatars.githubusercontent.com/ravindran-dev?size=220" width="110" alt="Ravindran S" />
</a>

<h3>Ravindran S</h3>

<a href="https://github.com/ravindran-dev">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=16&duration=2800&pause=900&color=7F3FF2&center=true&vCenter=true&width=520&height=32&lines=AI+%26+ML+Engineer;Linux+%26+Systems+Builder;Full-Stack+Developer;Edge+AI+%C2%B7+Wayland+%C2%B7+Rust" alt="AI & ML Engineer · Linux & Systems Builder · Full-Stack Developer" />
</a>

<p>
  <img src="https://img.shields.io/badge/B.E.%20CSE%20(AI%20%26%20ML)-Chennai%20Institute%20of%20Technology-7F3FF2?style=flat-square" alt="B.E. CSE (AI & ML), Chennai Institute of Technology" />
  <img src="https://img.shields.io/badge/Based%20in-Chennai%2C%20India-1f2937?style=flat-square" alt="Chennai, India" />
</p>

<sub>I build keyboard-first Linux desktops, small and fast edge-AI models, and full-stack products that run where people need them.</sub>

<br /><br />

<table>
  <tr>
    <td align="center" width="25%"><img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Animals/Penguin.png" width="36" alt="" /><br /><b>Linux &amp; Systems</b><br /><sub>Wayland desktops, Arch tooling, kernel-level security</sub></td>
    <td align="center" width="25%"><img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Hand%20gestures/Brain.png" width="36" alt="" /><br /><b>Edge AI &amp; ML</b><br /><sub>Sub-1 GFLOP vision models, local LLM agents</sub></td>
    <td align="center" width="25%"><img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Laptop.png" width="36" alt="" /><br /><b>Full-Stack</b><br /><sub>FastAPI, TypeScript and Next.js, native Kotlin</sub></td>
    <td align="center" width="25%"><img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Keyboard.png" width="36" alt="" /><br /><b>R NVIM</b><br /><sub>A fast, keyboard-first Neovim setup</sub></td>
  </tr>
</table>

<br />

<img src="https://skillicons.dev/icons?i=py,cpp,rust,go,ts,react,fastapi,pytorch,linux,arch,docker,aws&theme=dark" alt="Python, C++, Rust, Go, TypeScript, React, FastAPI, PyTorch, Linux, Arch, Docker, AWS" />

<br /><br />

<a href="https://ravindran-dev.github.io"><img src="https://img.shields.io/badge/Portfolio-ravindran--dev.github.io-7F3FF2?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
<a href="https://github.com/ravindran-dev"><img src="https://img.shields.io/badge/GitHub-ravindran--dev-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
<a href="https://www.linkedin.com/in/ravindran-s-982702327"><img src="https://img.shields.io/badge/LinkedIn-Ravindran%20S-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<br />
<a href="https://leetcode.com/u/ravindrans_dev/"><img src="https://img.shields.io/badge/LeetCode-ravindrans__dev-FFA116?style=for-the-badge&logo=leetcode&logoColor=111111" alt="LeetCode" /></a>
<a href="https://stackoverflow.com/users/32134462/ravindran-s"><img src="https://img.shields.io/badge/Stack%20Overflow-Ravindran%20S-F58025?style=for-the-badge&logo=stackoverflow&logoColor=white" alt="Stack Overflow" /></a>
<a href="mailto:ravindrans.dev@gmail.com"><img src="https://img.shields.io/badge/Email-ravindrans.dev%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>

<br /><br />

<a href="https://github.com/ravindran-dev"><img src="https://img.shields.io/github/followers/ravindran-dev?label=Follow%20%40ravindran-dev&style=social" alt="Follow @ravindran-dev" /></a>

<sub>If this project helped you, a star on the repo means a lot.</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=90&section=footer" width="100%" alt="" />

</div>

<!-- about-the-author:end -->
