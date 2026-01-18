# Assignment: Questionnaire Design and Sample Evaluation

## Requirements

The goal of this assignment is to practice developing and evaluating sampling materials.

### Part A - Survey Design:

Select one of the scenarios below and design a survey to meet the need(s) outlined in the prompt.

1.	In two to three sentences, describe the purpose of your survey
2.	Describe your target population, sampling frame, sampling units, and overall sampling strategy.
3.	Write a 5-10 question survey to address your chosen scenario below.

##### Scenarios
1.	You work in the Human Resources Department at a large tech company. Over the past few months, the company has been experiencing a high turnover rate across many of its departments, specifically within the entry- and lower-level positions. The company wishes to understand why this turnover is happening, and what changes need to occur to improve employee satisfaction.
2.	You work for a Canadian national political party during a federal election. Throughout the campaign period, your party has seen relatively high approval ratings, but an opposing party is also polling favorably and may still have a chance to win the election. You are one month away from the election and you want to understand what voters want from your party and its leader in order to maintain your lead and eventually win the election.
3.	You are a student researcher in the sociology department at the University of Toronto. You are working on a research project that concerns the relationship between music taste and age. This involves both comparisons between different people of different ages and comparisons of the same individual at different ages during their lifetime. You wish to understand to what extent age influences music taste, specifically as it relates to perceptions of popular music. Your results will be written into an academic paper that you hope to publish.

### Part B - Survey Evaluation:

For the **Canadian General Social Survey on Giving, Volunteering, and Participating, 2018 (cycle 33)**, conducted by Statistics Canada find any and all available documentation for the data gathered and identify and describe the survey features indicated below.

1. Sample type
2. Sample size
3. Target population
4. Sampling frame
5. Survey mode(s) 
6. Timeline
7. Response rate
8. Weights
9. Data processing
10. Cleaning, imputation, etc
11. Sources of error
12. Limitations, known biases, etc
13. Link to documentation and any additional sources used


# Your Changes

## Part A - Survey Design: 

The number of your chosen topic: `1`

Describe the purpose of your survey:
```
The purpose of this survey is to understand factors contributing to high turnover among entry and lower level employees at the company. The survey aims to identify aspects of the work experience associated with low job satisfaction and intentions to leave, in order to inform changes that may improve employee retention.
```

Describe your target population, sampling frame, sampling units, and observational units:
```
The target population is all current entry and lower level employees at the company. 
The sampling frame is the company’s internal human resources employee database. 
The sampling units and observational units are individual employees. 
The sampling strategy is a simple random sample drawn from the employee database, with the goal of producing a representative sample of the target population.
```

Your 5-10 question survey:
```
1. Overall, how satisfied are you with your current job role (rate 1-5)
(1- Strongly disagree, to 5- strongly agree)
2. I feel that my workload is manageable
(1- Strongly disagree, to 5- strongly agree)
3. I am satisfied with my compensation and benefits relative to my responsibilities
(1- Strongly disagree, to 5- strongly agree)
4. I feel valued and recognized for my contributions at work.
(1- Strongly disagree, to 5- strongly agree)
5. What can be some reasons you would consider leaving your position?
a. compensation
b. benefits
c. growth opportunities
d. the convenience of company location
e. other. please provide details.


```

## Part B - Survey Evaluation:

Identify and describe survey features:

```
1. Sample type
stratified two-phase design 
2. Sample size
The total sample size for the SGVP is 80,000 individuals (60,000 regular sample, 20,000 oversample).
3. Target population
The target population for the 2023 SGVP is all persons 15 years of age and older in Canada, excluding residents of the Yukon, Northwest Territories, and Nunavut, full-time residents of institutions, and residents of First Nations reserves.
4. Sampling frame
The 2021 long form Census of Population. Households selected for the census long form constituted the first phase, and individuals within those households constituted the second phase. 
5. Survey mode(s) 
Data are collected directly from survey respondents either through an electronic questionnaire (EQ) or through CATI (computer assisted telephone interviewing). Respondents were interviewed in the official language of their choice. Proxy interviews were not permitted. The average time to complete the survey is estimated at 45 minutes.
6. Timeline
Data collection took place from September 15, 2023 to March 30, 2024. The reference period was the 12 months preceding the interview date.
7. Response rate
The overall response rate was 40.9% (42.2% for the regular sample and 37.1% for the oversample).
8. Weights
weights were adjusted so that the weighted income distribution of 2023 SGVP matched the 2022 Canadian Income Survey (CIS) distribution by province.

A weighting factor is made available to analysts on the microdata file:

WGHT_PER: This is the basic weighting factor for analysis at the person level, i.e., to calculate estimates of the number of persons (non-institutionalized and aged 15 and over) having one or several given characteristics.

In addition to the estimation weights, bootstrap weights have been created for the purpose of design-based variance estimation.

9. Data processing
The 2023 SGVP used the Social Survey Processing Environment (SSPE), a set of generalized processing steps and utilities, to allow subject matter and survey support staff to specify and run the processing of the survey in a timely fashion with high quality outputs. The SSPE is a structured environment that monitors the processing of data, ensuring best practices and harmonized business processes are followed.

Edits were performed automatically and manually at various stages of processing at macro and micro levels. Data verification was carried out using consistency and flow edits. A series of checks were done to ensure the consistency of the survey data, for example, checking the respondent's reported age against the date of birth coming from the sample file. Flow edits were used to ensure respondents followed the correct path and fix off-path situations.

Most error detection was done through pre-determined edits programmed into the EQ system, which allows for a valid range of codes for each question and built-in edits, and automatically follows the flow of the questionnaire.

Head office performed the same checks as the EQ system as well as more specific validation of edits that are beyond the scope of automated flow and consistency edits. Records with missing or incorrect information were, in a small number of cases, completed, corrected deterministically, or imputed from other information on the questionnaire.

10. Cleaning, imputation, etc
Missing or inconsistent data were addressed through deterministic corrections and imputation.
Except in a few cases, all imputations were made using donor imputation. This method uses donor records selected through a score function to impute missing values. Recipient records (records with item or partial non-response) were matched with donor records based on shared characteristics. The donor with the highest score filled in the missing information. If multiple donors had the highest score, one was randomly selected. Mean imputation was used when donor imputation could not be used.

Imputation was carried out in 4 blocks:

(1) imputation of personal income and family income;
(2) imputation of variables related to donations;
(3) imputation of the formal volunteering variables; and
(4) imputation of the informal volunteering variables.

The SGVP imputation process worked well and helped to fill incomplete responses with the experience of other respondents with similar or identical characteristics. This adds to the number of units used in any analysis performed by researchers.
11. Sources of error
The 2023 SGVP used the Social Survey Processing Environment (SSPE), a set of generalized processing steps and utilities, to allow subject matter and survey support staff to specify and run the processing of the survey in a timely fashion with high quality outputs. The SSPE is a structured environment that monitors the processing of data, ensuring best practices and harmonized business processes are followed.

Edits were performed automatically and manually at various stages of processing at macro and micro levels. Data verification was carried out using consistency and flow edits. A series of checks were done to ensure the consistency of the survey data, for example, checking the respondent's reported age against the date of birth coming from the sample file. Flow edits were used to ensure respondents followed the correct path and fix off-path situations.

Most error detection was done through pre-determined edits programmed into the EQ system, which allows for a valid range of codes for each question and built-in edits, and automatically follows the flow of the questionnaire.

Head office performed the same checks as the EQ system as well as more specific validation of edits that are beyond the scope of automated flow and consistency edits. Records with missing or incorrect information were, in a small number of cases, completed, corrected deterministically, or imputed from other information on the questionnaire.

12. Limitations, known biases, etc
Common sources of these errors are imperfect coverage and non-response. Coverage errors (or imperfect coverage) arise when there are differences between the target population and the surveyed population. Persons without good contact information represent a part of the target population that was excluded from the surveyed population. To the extent that the excluded population differs from the rest of the target population, the results may be biased. In general, since these exclusions are small, one would expect the biases introduced to be small.

Non-response could occur at several stages in this survey. Survey estimates will be adjusted (i.e. weighted) to account for non-response cases. Other types of non-sampling errors can include response errors and processing errors.
The main method used to reduce non-response bias involved a series of adjustments to the survey weights to account for nonresponse as much as possible. Information was extracted from the frame and used to model and adjust for non-response.

13. Link to documentation and any additional sources used
https://www23.statcan.gc.ca/imdb/p2SV.pl?Function=getSurvey&SDDS=4430

```

## Rubric

-	All required components are present and complete **Complete / Incomplete**
-	Choice of sampling strategy for Part A is justified and related to survey purpose **Complete / Incomplete**
-	Information for Part B is complete and correct **Complete / Incomplete**

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 14 January 2026`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (a2_survey_design_and_evaluation.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/sampling/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ √] Create a branch called `assignment-2`.
- [√ ] Ensure that the repository is public.
- [√ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via the help channel in Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
