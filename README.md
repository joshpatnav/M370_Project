# Best Age to Collect Social Security Benfits - M370_Project

## Project Overview

Social Security retirement benefits provide individuals with a source of income during retirement. Individuals can begin collecting retirement benefits as early as age 62 or delay collecting benefits until age 70 to receive a larger monthly payment.

However, receiving a larger monthly payment does not necessarily mean that an individual will receive more money throughout their lifetime. Individuals who begin collecting benefits earlier receive smaller monthly payments over a longer period, while individuals who delay collecting benefits receive larger monthly payments over a shorter period.

The purpose of this project is to develop a mathematical model that determines the optimal age to begin collecting Social Security retirement benefits. The model considers several factors, including annual income, expected lifespan, marital status, dependents, inflation adjustments, and the time value of money.

The objective of the model is to maximize the Net Present Value (NPV) of the total Social Security benefits received by a household throughout retirement.

## How to run GUI:

1. Download or clone this repository.

2. Open MATLAB.

3. Navigate to the directory containing the project files.

4. Enter socialSecurityGUI in the MATLAB Command Window.

5. Enter the requested household information and retirement assumptions.

6. Click Continue to generate the optimization results.

## Supported Household Scenarios

The model supports four household scenarios:

Single without dependents

The model determines the optimal claiming age for an individual based on their estimated retirement benefits, expected lifespan, and financial assumptions.

Single with dependents

In addition to the individual's retirement benefits, the model considers potential benefits received by eligible dependents. These additional benefits may influence the optimal claiming age.

Married without dependents

The model considers the retirement benefits of both individuals, including approximate spousal benefits. Instead of determining a single claiming age, the model evaluates combinations of claiming ages to maximize the total household benefits.

Married with dependents

The model considers individual retirement benefits, spousal benefits, and dependent benefits. The objective is to determine the combination of claiming ages that maximizes the overall household NPV.

## Function Explanation:

### calculateHouseholdBenefits.m
Calculates the estimated Social Security benefits received by a household based on its claiming strategy. 

### calculateHouseholdNPV.m
Calculates the Net Present Value (NPV) of the household's estimated lifetime Social Security benefits. The discount rate accounts for the time value of money, while the COLA rate accounts for assumed increases in benefits over time.

### calculatePIA.m
Calculates the estimated Primary Insurance Amount (PIA), which represents the monthly Social Security retirement benefit an individual would receive at their Full Retirement Age (FRA).

### calculateWorkerBenefit.m
Calculates an individual's Social Security retirement benefit based on their Primary Insurance Amount and selected claiming age. Benefits are adjusted to account for early or delayed claiming.

### optimizeHousehold.m
Evaluates different Social Security claiming strategies to identify the claiming age or combination of claiming ages that maximizes the household's Net Present Value.

### socialSecurityGUI.m
Creates and manages the graphical user interface for the application. This function collects user information, manages household scenarios, validates retirement assumptions, executes the optimization model, and displays the results through an interactive dashboard.



## Collaborators:
- Josh Navarro
- Isaac Carranza
- Emiliano Rodriguez
