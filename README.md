# 🚌 Intelligent Bus Driver Guidance System

This project is a Java/Maven application developed as part of a Software Engineering assignment at RMIT University, focused on managing bus drivers and buses with strict validation rules, backed by unit testing, integration testing, and CI/CD via GitHub Actions.

## 📂 Project Summary

The system manages Driver and Bus records — supporting Add, Retrieve, Update, and Count operations — with validation rules covering ID formats, licence restrictions, capacity limits, and age/experience-based driving eligibility. Data is persisted using human-readable TXT/JSON files. The project was built collaboratively, applying full SDLC practices from requirements through to testing and CI/CD.

## 🔧 Features
- Driver management with validation (unique ID format, address/birthdate format, licence update restrictions, immutable fields)
- Bus management with validation (unique ID format, capacity rules, age/licence/experience-based restrictions)
- File-based persistence using TXT/JSON
- Automated CI/CD — GitHub Actions runs the full test suite on every push/PR

## 📅 Technologies Used
- Java
- Maven
- JUnit 5
- GitHub Actions (CI/CD)
- Git / GitHub

## 🧪 Testing
Comprehensive unit and integration test cases were written and documented for both Driver and Bus components, covering normal cases, invalid inputs, and edge cases across all validation rules. Full test case documentation authored alongside the test suite.

## 📋 How to Run
1. Clone this repository
2. Ensure Java and Maven are installed
3. Run `mvn install` to build the project
4. Run `mvn test` to execute the test suite

## 👨‍💻 Team Members
- Casper Choi (s4170477@student.rmit.edu.au) → Test case documentation and testing
- Shengheng Weng (s4165092@student.rmit.edu.au) → Test case documentation and testing
- Hoang Nam Khanh Ngo (s4063826@student.rmit.edu.au) → Repository setup
