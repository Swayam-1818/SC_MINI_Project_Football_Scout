
# ⚽ Football Scout AI

## Intelligent Football Player Selection and Replacement Recommendation System Using Mamdani Fuzzy Logic

**M.Tech Computer Engineering | Soft Computing Mini Project**

**Developed by:** Swayam Deokar

## Project Overview

Football Scout AI is an intelligent football scouting and player replacement recommendation system developed using Mamdani Fuzzy Logic. The system evaluates football players based on their technical skills, physical abilities, overall ratings, defensive capabilities and individual skills.

An interactive Streamlit dashboard enables users to analyze football clubs, identify weak players and recommend suitable replacements based on playing positions, fuzzy suitability scores and budget constraints.

## Objectives

- Apply Soft Computing techniques to football player evaluation.
- Identify weak players within football clubs.
- Recommend suitable replacement players.
- Support budget-based player selection.
- Provide interactive player comparison and visualization.
- Demonstrate the practical application of Mamdani Fuzzy Inference.

## Dataset

| Parameter | Description |
|---|---|
| Dataset | FIFA 20 Player Dataset |
| Total Players | 18,278 |
| Original Attributes | 104 |
| Selected Attributes | 15 |
| Football Clubs | 698 |
| Cleaned Dataset | players_clean.csv |

## Methodology

The system uses Mamdani Fuzzy Inference with five input variables:

- Overall Rating
- Technical Ability
- Defending Ability
- Physical Ability
- Skill Ability

Triangular membership functions classify input values into Low, Medium and High categories.

The fuzzy inference system uses 12 fuzzy rules and centroid defuzzification to generate a suitability score between 0 and 100.

The output categories are Poor, Average, Good and Excellent.

## System Workflow

1. Dataset collection and preprocessing
2. Input variable preparation
3. Fuzzy membership function generation
4. Fuzzy rule evaluation
5. Mamdani fuzzy inference
6. Centroid defuzzification
7. Position and budget filtering
8. Player recommendation and visualization

## Dashboard Features

### Club Analysis

- Football club selection
- Squad analysis
- Weak player identification
- Budget-based replacement recommendations
- Top five suitable replacement players

### Player Analysis

- Individual player selection
- Player profile and attributes
- Position-based replacement recommendations
- Fuzzy suitability evaluation
- Player comparison

### Interactive Visualizations

- Radar charts
- Attribute comparison charts
- Fuzzy suitability gauges
- Membership function visualization
- Player photographs, where available
- Downloadable scouting reports

## Technologies Used

- Python
- Streamlit
- Pandas
- NumPy
- Scikit-Fuzzy
- Plotly
- SciPy
- Google Colab
- Wikipedia API
- GitHub

## Installation and Execution

### Step 1: Clone the repository

```bash
git clone https://github.com/Swayam-1818/SC_MINI_Project_Football_Scout.git
```

### Step 2: Open the project directory

```bash
cd SC_MINI_Project_Football_Scout
```

### Step 3: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Run the application

```bash
streamlit run app.py
```

The application can be accessed through the local URL displayed in the terminal.

## Repository Structure

```text
SC_MINI_Project_Football_Scout/
├── app.py
├── players_clean.csv
├── requirements.txt
└── README.md
```

## Applications

- Football player scouting
- Squad improvement
- Player replacement analysis
- Budget-based transfer planning
- Sports performance analytics
- Fuzzy logic decision-support systems

## Limitations

- Recommendations are based on historical FIFA 20 player attributes.
- Player ratings do not represent current real-world performance.
- Player photographs depend on external API availability.
- Recommendations provide decision support rather than guaranteed real-world outcomes.
## 🚀 Run Dashboard in Google Colab

The project provides a simplified Google Colab notebook containing only three code cells to launch the interactive Football Scout AI dashboard without executing the complete implementation notebook.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Swayam-1818/SC_MINI_Project_Football_Scout/blob/main/SC_Mini_project_Demo.ipynb)
### Execution Instructions

1. Click the **Open in Colab** button above.
2. Connect to the Google Colab runtime.
3. Execute the three cells sequentially:
   - **Cell 1:** Download the GitHub repository and install required dependencies.
   - **Cell 2:** Start the Streamlit dashboard server.
   - **Cell 3:** Generate the dashboard access link.
4. Click the generated link to open Football Scout AI.
5. Keep the Google Colab runtime connected while using the dashboard.

### Requirements

- Google account
- Active internet connection
- Google Colab runtime

No manual dataset uploading, Google Drive mounting or local software installation is required.

**Note:** The generated dashboard URL is temporary and remains accessible while the Colab runtime and Streamlit server are active.
## Project Demo Video

Watch the complete working demonstration of Football Scout AI, including Club Analysis, Player Analysis, Mamdani Fuzzy Logic-based player recommendations and interactive dashboard features.

[▶ Watch Project Demo Video](https://drive.google.com/file/d/1Ju8hwSwU8KEz3OqT4HW8KVYETvGsqQJS/view?usp=drive_link)

## Conclusion

Football Scout AI demonstrates the practical implementation of Mamdani Fuzzy Logic in sports analytics. The system combines fuzzy reasoning, player attributes, position requirements and budget constraints to provide interpretable football player replacement recommendations through an interactive dashboard.

## Acknowledgements

- FIFA 20 Player Dataset
- Scikit-Fuzzy
- Streamlit
- Plotly
- Wikipedia API

Developed for academic and educational purposes as part of the M.Tech Soft Computing curriculum.
