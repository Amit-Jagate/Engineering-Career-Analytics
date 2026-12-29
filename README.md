# 🎓 Engineering Student Career Preferences & Readiness Analytics

## 🌐 Live Interactive Dashboard



**Live Project:** [Explore Interactive Tableau Dashboards](https://public.tableau.com/views/Engineering_Career_Analytics_Revised/CareerChallengesStudentSupport)

Explore engineering students' career preferences, technical skills, career readiness, salary expectations and career challenges through interactive visualizations.

---

## 📌 Project Overview

Engineering Student Career Preferences & Readiness Analytics is an end-to-end data analytics and business intelligence project designed to understand the career aspirations, technical competencies, practical experience and challenges of engineering students.

The project uses primary survey data independently collected from engineering students rather than relying on publicly available datasets.

The collected data was processed, analyzed and visualized using Tableau to generate meaningful insights that can support students, faculty members and educational institutions in making informed career development decisions.

## 🎯 Business and Research Objectives

- Identify the most preferred career paths among engineering students.
- Understand students' career clarity and confidence.
- Evaluate self-reported technical skill proficiency.
- Analyze internship and practical learning experiences.
- Understand students' salary expectations.
- Identify major career planning challenges.
- Evaluate career guidance and institutional support requirements.
- Generate actionable recommendations for improving career readiness.

## 📊 Dataset Overview

| Attribute              | Description                                |
| ---------------------- | ------------------------------------------ |
| Dataset                | Career Preferences of Engineering Students |
| Data collection        | Primary academic survey                    |
| Total respondents      | 55                                         |
| Original attributes    | 28                                         |
| Target population      | Engineering students                       |
| Data format            | CSV                                        |
| Analysis type          | Descriptive and exploratory analysis       |
| Visualization platform | Tableau                                    |
| Deployment             | Tableau Public                             |

### Dataset Categories

- Academic year and engineering branch.
- Academic performance.
- Preferred career paths.
- Career clarity and confidence.
- Technical skill proficiency.
- Internship and project experience.
- Career influencing factors.
- Expected starting salary.
- Career guidance.
- Career challenges.
- Student support requirements.

## 🛠️ Technology Stack

| Technology     | Purpose                                      |
| -------------- | -------------------------------------------- |
| Tableau        | Dashboard development and data visualization |
| Python         | Data preprocessing and exploratory analysis  |
| Pandas         | Data cleaning and transformation             |
| CSV            | Survey data storage                          |
| Tableau Public | Interactive dashboard deployment             |
| GitHub         | Project documentation and version control    |

## 🔄 Project Architecture

```text
Primary Survey Data Collection
              │
              ▼
      Raw Survey Dataset
              │
              ▼
     Data Quality Assessment
              │
              ▼
 Data Cleaning & Transformation
              │
              ▼
  Exploratory Data Analysis
              │
              ▼
   Tableau Data Connection
              │
              ▼
   Calculated Fields & KPIs
              │
              ▼
 Interactive Dashboard Development
              │
              ▼
    Insights & Recommendations
              │
              ▼
    Tableau Public Deployment
```

## 🧹 Data Cleaning and Preprocessing

The data preparation process included:

- Dataset inspection and validation.
- Missing value identification.
- Duplicate record detection.
- Data type standardization.
- Column name standardization.
- Unnecessary whitespace removal.
- Multiple-choice response normalization.
- Ordinal skill proficiency transformation.
- Respondent count validation.
- Handling incomplete survey responses.
- Privacy considerations for public deployment.

Missing internship responses were retained as missing values rather than incorrectly classified as students without internship experience.

Multiple-choice questions were analyzed using appropriate respondent counts to avoid misleading percentages.

---

## 📈 Dashboard 1 — Student Profile & Career Preferences

### Objective

Understand the academic background, career aspirations and future expectations of engineering students.

### Analytical Questions

- How many students participated in the survey?
- Which career path is most preferred?
- How confident are students about their preferred careers?
- How clear are students about their career goals?
- How are students distributed across academic years?
- Which engineering branches participated in the survey?
- How do career preferences differ across branches?
- What starting salaries do students expect?
- What are students planning after graduation?

### Key Performance Indicators

- Total respondents.
- Average career clarity.
- Average career confidence.
- Most preferred career path.

---

## 📊 Dashboard 2 — Skills & Career Readiness

### Objective

Evaluate students' technical competencies, practical experience and preparedness for their preferred careers.

### Analytical Questions

- Which technical skills are considered most important?
- What are students' current skill proficiency levels?
- Which skills require further development?
- How does skill proficiency vary across engineering branches?
- What internship experience do students have?
- How many students have practical project experience?
- How does career confidence vary with practical experience?
- What is the relationship between technical proficiency and career confidence?

### Technical Skill Areas

- Programming.
- Data analysis and visualization.
- Databases and SQL.
- Web and mobile application development.
- Artificial intelligence and machine learning.
- Cloud computing, cybersecurity and networking.
- Core engineering tools.
- Communication and presentation.

### Skill Proficiency Scoring

| Proficiency Level | Score |
| ----------------- | ----: |
| Beginner          |     1 |
| Intermediate      |     2 |
| Advanced          |     3 |

These scores represent students' self-reported proficiency rather than independently assessed technical ability.

---

## 📉 Dashboard 3 — Career Challenges & Student Support

### Objective

Identify major career planning barriers and understand the support students expect from educational institutions.

### Analytical Questions

- Which factors influence students' career decisions?
- What are the most common career challenges?
- Where do students receive career guidance?
- How helpful is the available career guidance?
- What support do students require from their institutions?
- How do career challenges differ across academic years?
- What support is required for different career preferences?

### Key Analytical Areas

- Career influencing factors.
- Career planning barriers.
- Career guidance sources.
- Career guidance helpfulness.
- Institutional support requirements.
- Internship and placement assistance.
- Career development opportunities.

---

## 💡 Key Analytical Findings

| Metric                                                            |   Result |
| ----------------------------------------------------------------- | -------: |
| Total survey respondents                                          |       55 |
| Duplicate records identified                                      |        0 |
| Average career clarity                                            | 3.53 / 5 |
| Average career confidence                                         | 3.65 / 5 |
| Preference for Data Science, Analytics or AI/ML                   |    36.4% |
| Respondents selecting programming as an important skill           |    56.4% |
| Respondents requesting internship and placement support           |    65.5% |
| Respondents identifying lack of career information as a challenge |      40% |
| Technical skill ratings analyzed                                  |      440 |

### Key Insights

- Data Science, Analytics and Artificial Intelligence represent a prominent career preference among surveyed students.
- Programming is considered an important skill for career development.
- Students report slightly higher career confidence than career clarity.
- Internship and placement support represent a significant institutional support requirement.
- Lack of career information remains an important challenge.
- Technical skill development and structured career guidance present opportunities for improving student readiness.

## 🚀 Actionable Recommendations

Based on the survey findings, educational institutions could consider:

1. Conducting industry-oriented technical workshops.
2. Providing structured career counseling sessions.
3. Increasing internship and placement preparation opportunities.
4. Encouraging academic and personal project development.
5. Organizing mentorship sessions with industry professionals.
6. Improving access to reliable career information.
7. Providing technical training aligned with students' preferred career paths.
8. Supporting communication, presentation and professional development skills.

## ✨ Dashboard Features

- Interactive data exploration.
- Key performance indicators.
- Categorical and numerical comparisons.
- Career preference analysis.
- Technical skill proficiency analysis.
- Survey response analysis.
- Multiple-choice response analysis.
- Professional dashboard layouts.
- Tableau-based data storytelling.
- Online dashboard accessibility.

## 📂 Repository Structure

```text
Engineering-Career-Analytics/
│
├── Engineering_Career_Analytics_Revised.twbx
│
└── README.md
```

## ▶️ How to Use the Project

### Option 1: Explore Online

No installation is required.

[Open Live Tableau Dashboard](https://public.tableau.com/views/Engineering_Career_Analytics_Revised/CareerChallengesStudentSupport)

### Option 2: Run Locally

1. Clone this repository:

```bash
git clone https://github.com/Amit-Jagate/Engineering-Career-Analytics.git
```

2. Install Tableau Desktop or Tableau Public Edition.

3. Open the following packaged workbook:

```text
Engineering_Career_Analytics_Revised.twbx
```

4. Explore the available worksheets and dashboards.

5. Modify the visualizations or perform additional analysis as required.

## 🔒 Data Privacy

This project uses academic survey responses collected for analytical and educational purposes.

Public-facing analysis should exclude personally identifying information and confidential student details.

The project focuses on aggregate survey patterns rather than identifying individual respondents.

## ⚠️ Research Limitations

- The survey contains a relatively small sample of 55 respondents.
- Technical proficiency ratings are self-reported.
- Some survey questions contain missing responses.
- Multiple-choice response percentages may exceed 100% when combined.
- The findings represent surveyed participants and may not represent all engineering students.
- Observed relationships do not establish causation.
- The dataset represents a cross-sectional survey rather than a longitudinal study.

## 🔮 Future Enhancements

- Increase the survey sample size.
- Collect responses from multiple engineering institutions.
- Conduct semester-wise career readiness analysis.
- Incorporate additional academic and professional development indicators.
- Develop more detailed skill-gap assessments.
- Introduce career recommendation models.
- Automate survey data preprocessing.
- Track changes in career preferences over time.

## 🎯 Skills Demonstrated

| Category              | Skills                                         |
| --------------------- | ---------------------------------------------- |
| Data Collection       | Primary survey data collection                 |
| Data Preparation      | Data cleaning, transformation and validation   |
| Data Analysis         | Exploratory and descriptive analysis           |
| Business Intelligence | Tableau dashboard development                  |
| Data Visualization    | KPI analysis and visual comparisons            |
| Research Analytics    | Survey interpretation and analytical reasoning |
| Data Storytelling     | Communicating findings and recommendations     |
| Deployment            | Tableau Public publishing                      |
| Version Control       | GitHub project management                      |

## 👨‍💻 Author

**Amit Jagate**

Computer Science and Data Science Student
Bangalore Institute of Technology, Bengaluru

Aspiring Data Analyst passionate about transforming raw data into actionable insights through data analytics, business intelligence and visualization.

- **GitHub:** [Amit Jagate](https://github.com/Amit-Jagate)
- **Project Repository:** [Engineering Career Analytics](https://github.com/Amit-Jagate/Engineering-Career-Analytics)
- **Live Dashboard:** [Tableau Public](https://public.tableau.com/views/Engineering_Career_Analytics_Revised/CareerChallengesStudentSupport)

## 🙏 Acknowledgements

Special thanks to all engineering students who participated in the academic survey and contributed valuable responses to this project.

---

⭐ If you find this project interesting or useful, consider giving this repository a star!

**Turning survey data into meaningful career insights.**
