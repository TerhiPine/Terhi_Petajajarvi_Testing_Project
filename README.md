## Testing Project – GitLab Web Application
# Project Overview

This repository contains a software testing project for the GitLab web application.
The purpose of this project is to apply theoretical software testing knowledge into practice by creating test cases, executing tests, and reporting bugs for a real-world application.

The project focuses on manual functional testing using structured test cases and bug reports.

# Project Objectives

Create test cases for different pages of the GitLab application

Apply positive and negative testing techniques

Perform CRUD operation testing

Identify and document bugs using a standard bug report template

Understand real-world testing workflows and documentation practices

# Scope of Testing

The following GitLab pages were tested:

Register Page

User registration with valid and invalid data

Social login options (Google, GitHub, Salesforce)

Project Page

Create blank project

Create project from template

Update project name

Delete project

Negative testing (duplicate project name)

Bug reporting (UI typo)

Issue Page

Create issue

Update issue title

Create another issue with reused title

Delete issue

# Repository Structure
Firstname_Lastname_Testing_Project/
│
├── PageObject/
│   ├── 03_RegisterPage.txt
│   ├── 04_ProjectPage.txt
│   └── 05_IssuePage.txt
│
├── BugReports/
│   ├── 01_Template_BugReport.md
│   └── 02_ProjectPageReport.md
│
├── Screenshots/
│   ├── bug_screenshot_1.png
│   └── bug_screenshot_2.png
│
├── TestReports/
│   └── Testing_Report.pdf
│
└── README.md

# Bug Reporting

Bug reports are written using a structured template and include:

Summary

Steps to reproduce

Actual vs expected behavior

Screenshots

Priority and assignment

Example bug reported:

Typographical error: "Create black project" instead of "Create blank project"

# Tools & Technologies Used

Manual Testing

GitLab (Live Web Application)

Markdown (.md) for documentation

Visual Studio Code

Git & GitHub for version control



# Learning Outcome

This project helped in understanding how theoretical testing concepts are applied in real-world scenarios. It improved skills in test case design, bug reporting, and structured documentation while working with a live application.
