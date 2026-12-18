# James Cook

First-year Computer Science student at the University of Warwick. I like building things from first principles before reaching for a library. On solo projects, the derivation is the part I actually want to understand.

## Focus

- **Machine learning:** implementing the maths (gradient descent, backpropagation) rather than calling a framework
- **Algorithms and mathematical computing:** number theory, combinatorics, probability and complexity
- **C and low-level thinking:** alongside Python for prototyping and numerical work

## Projects

### eta. – Asteroid Mining Planner
*WHACK hackathon, Warwick, Nov 2026 · team of 4, 24 hours · Python (NumPy, FastAPI), TypeScript (Next.js)*

Chooses which asteroids to mine and where to place processing stations for a target product. Models 65,000 real asteroids from IMCCE's SsODNet, mapping size and composition class to element tonnages, with production chains as directed acyclic graphs. Stations are placed with weighted k-means in a 5-D orbital embedding, and a 1,000-draw Monte Carlo over compositions gives 5th–95th percentile ranges. I sourced the dataset, built the interface and co-designed the clustering.
→ [Repo](https://github.com/JamesaCook5/eta.-WHACK)

### Project Euler
*Oct 2024 – present · C and Python*

75+ problems, mostly in C, where there is no arbitrary-precision arithmetic or number-theory library to lean on, so I implement them myself. For Problem 213 I avoided a 900-flea joint state space by propagating each flea's distribution through the grid's transition matrix and applying linearity of expectation. The derivation is written up in LaTeX.
→ [Repo](https://github.com/JamesaCook5/projecteuler)

### Cardiovascular Risk Prediction System
*A-level NEA, 2025–2026 · Python (NumPy, Pandas, Tkinter)*

End-to-end risk prediction on ~64,000 records: data cleaning, feature engineering and logistic regression, with gradient descent written from scratch in NumPy. **~72.7% accuracy on test data.**
→ [Repo](https://github.com/JamesaCook5/Cardiovascular-Risk-Prediction-System)

### Data Distributions
*Summer 2025 · Python (Matplotlib)*

Plots of real-world data showing the distributions studied at A-level, putting a picture to a topic usually met only on paper.
→ [Repo](https://github.com/JamesaCook5/dataDistribution)

## Skills

**Languages:** Python, C, Java, TypeScript, JavaScript, SQL, HTML/CSS
**Libraries & frameworks:** NumPy, Pandas, Matplotlib, Seaborn, Tkinter, FastAPI, React, Next.js
**Tools:** Git, Linux, LaTeX

## Outside code

I tutor A-level maths and computer science, and I make short educational videos on the same topics (1.3M likes so far).

## Get in touch

Always happy to hear about interesting problems, internships or projects to collaborate on.