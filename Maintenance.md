# 1. Introduction
This diagnostic report presents the results of a static analysis performed on the project using Maven Site reports. The objective is to identify potential maintenance issues, analyze their impact, define priorities, evaluate feasibility, and establish a structured maintenance plan.

# 2. Exploratory analysis of possible changes

## 2.1 FindBugs analysis (BAD_PRACTICE)

FindBugs found 1 bug.

- *Bug type:* NM_CLASS_NAMING_CONVENTION
- *Class:* testing2
- *Priority:* Medium
- *Category:* BAD_PRACTICE

## 2.2 Screenshot evidence

<img width="1102" height="557" alt="image" src="https://github.com/user-attachments/assets/02e1a544-2e7e-4c61-bb8d-11d2ca095019" />

<img width="1021" height="86" alt="image" src="https://github.com/user-attachments/assets/ebfd05e1-cc09-426b-be3e-994fb6d89ff1" />

# 3. PMD analysis

In the PMD we find violations for the following classes:

*AirlineCustomer.java*

<img width="1071" height="528" alt="image" src="https://github.com/user-attachments/assets/c47e329a-1553-4a05-8fba-9aa1b4a8ed10" />

*FareRecommendationSystem.java*

<img width="1071" height="631" alt="image" src="https://github.com/user-attachments/assets/6ec01f89-359b-4f90-a0ed-d8d75f09eab6" />
<img width="1071" height="487" alt="image" src="https://github.com/user-attachments/assets/f43b5aee-b9a2-4339-a64b-6cf722b7eac5" />

*TypeFare.java*

<img width="1071" height="200" alt="image" src="https://github.com/user-attachments/assets/12ed7b13-f2a9-44f1-bae9-e6882a786d1e" />

*testing2.java*

<img width="1071" height="491" alt="image" src="https://github.com/user-attachments/assets/1eb2e933-1b92-44e7-946a-bb435e98c911" />

## 3.1 Priority criterion

The priority of maintenance actions is determined using the following criteria:

Impact on program correctness
- Risk of runtime errors
- Effect on maintainability
- Effort required to apply the change

Priority levels:

- P1 (High): Correctness bugs affecting execution
- P2 (Medium): Structural and maintainability issues
- P3 (Low): Cosmetic and style improvements

| change                                | Type | Priority | Reason |
|---------------------------------------|:----:|:--------:|--------|
|fix NM_CLASS_NAMING_CONVENTION | Corrective | 1 | Violating naming conventions reduces readability and professionalism but has no functional impact. |
| Missing package declaration (multiple classes) | Perfective | 2 | Classes with only static methods should be utility classes. |
| DesignForUtilityClass (all methods static) |  Preventive   |    2     | Variables, methods and classes not declared final or protected for future extension |
| Hidden / confusing variable usage | Preventive |   1  | The detected anomalies indicate that variables are defined multiple times without proper use |
| LawOfDemeter (method chaining)       |  Perfective   |    2     | Refactoring reduces dependencies and eases future changes. |
| Missing documentation (empty constructor) |  Perfective  |    3     | An undocumented empty constructor reduces code understandability |
