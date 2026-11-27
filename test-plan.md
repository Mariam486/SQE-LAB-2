
# Test Plan: University Student Portal - Course Registration Module

## 1. Introduction

This test plan describes how the Course Registration module of the University Student Portal will be tested.

## 2. Objectives

- Check that students can add courses with available seats.
- Check that students cannot add courses that are full.
- Check that students cannot register for more than 6 courses.
- Check that students cannot register for the same course twice.
- Check that students can drop registered courses before the deadline.

## 3. Scope

**In scope:** Adding courses, checking course availability, course registration limits, duplicate course registration, and dropping courses.

**Out of scope:** Student login, fee payment, examination results, and course content management.

## 4. Requirements to be Tested

| ID | Requirement |
|----|-------------|
| REQ-01 | Student can add an open course with available seats |
| REQ-02 | System does not allow adding a full course |
| REQ-03 | Student cannot register for more than 6 courses |
| REQ-04 | System does not allow adding the same course twice |
| REQ-05 | Student can drop a registered course before the deadline |

## 5. Test Approach

- Manual testing using test cases written in a spreadsheet.
- Both positive and negative test cases will be performed.
- Boundary testing will be performed for the 6-course registration limit.
- Defects will be recorded in GitHub Issues.

## 6. Test Environment

- Windows laptop with Google Chrome.
- Test version of the University Student Portal.
- A registered student test account.
- Sample courses with available seats and full capacity.
- Test data for course registration and dropping courses.

## 7. Roles

| Role | Name | Responsibility |
|------|------|----------------|
| Test Lead | Your Name | Prepares the test plan and reviews results |
| Tester | Your Name | Designs and runs the test cases |

## 8. Schedule

| Activity | Day |
|----------|-----|
| Prepare the test plan | Day 1 |
| Write test cases and RTM | Day 2 |
| Run the test cases | Day 3 to 4 |
| Report the results | Day 5 |

## 9. Entry and Exit Criteria

**Entry:** Requirements approved, test portal ready, student test account created, and test data available.

**Exit:** All test cases executed, no open High priority defects, and every requirement has at least one test case.

## 10. Risks

| Risk | What we will do |
|------|-----------------|
| Test portal is not available | Ask developers for a backup test server |
| Course seat availability changes | Prepare separate test data for available and full courses |
| Requirements change | Update test cases and the RTM |

## 11. Deliverables

Test plan, test cases, Requirements Traceability Matrix (RTM), and defect list.
