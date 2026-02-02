## CLINICAL TRIALS COMPLETION ANALYSIS BY PHASE

### Project Overview  
This project analyzes clinical trial completion status across phases 1-4 using publicly available data from ClinicalTrials.gov.  The objective is to understand how trial completion, failure, and ongoing status vary by phase and overall, and to present these findings using clear, reproducible analytics and visualizations.  This project demonstrates business analytics and healthcare analytics skills, including data cleaning, aggregation, and storytelling with data.


### Data Source  
ClinicalTrials.gov (AACT database)  
Downloaded from https://aact.ctti-clinicaltrials.org/downloads


### Methodology  

Studies were grouped into following 3 status catagories.  Overall composition (counts) of Completed, Ongoing and Failed trials were calculated and plotted.

* **Completed**
  * COMPLETED
* **Ongoing**
  * ACTIVE_NOT_RECRUITING
  * ENROLLING_BY_INVITATION
  * NOT_YET_RECRUITING
  * RECRUITING
  * UNKNOWN
* **Failed**
  * SUSPENDED
  * TERMINATED
  * WITHDRAWN
 

### Key Findings

* Across all phases, approximately 60% of trials are completed.
* Phase 1 has the highest completion rate (67%) and lowest failure rate (11%).
* Phase 2 has the lowest completion rate (52%) with highest failure (16%) and ongoing (32%) rates.
* Approximately 20-30% of trials are ongoing across different phases.
* Failure rates (trials not completed) remain relatively stable (~11-16%) across phases.


### Visualizations
* Trial status by phase
![Trial Status by phase](figures/trial_status_by_phase.png)

* Overall trial status
![Overall Trial Status](figures/overall_trial_status.png)


### Limitations
* Ongoing trials may later transition to "Completed" or "Failed" and the results can change as ongoing trials progress.  Therefore, results only reflect trial status at the time of analysis.
* The analysis is trial-level and does not track progress of individual drugs across phases.
* Timing and duration of trials were not considered.

### Tools & Skills Demonstrated
* **Python** (pandas, NumPy)
* **Data cleaning & feature engineering**
* **Exploratory data analysis (EDA)**
* **Data visualization** (Matplotlib)
* **Healthcare / biotech domain knowledge**