# ISO/IEC 2510 Software Quality Evaluation Tool

This project is a Java-based measurement tool designed to evaluate software system quality based on the **ISO/IEC 25010** (Product Quality Model) and **ISO/IEC 25023** (Measurement Metrics) standards.

## 1. Objective
The main goal of this application is to:
* Model software quality characteristics and sub-characteristics using OOP principles.
* Calculate normalized scores (1-5) for various technical metrics.
* Identify the weakest quality dimension of a software system to guide improvement efforts.

## 2. Quality Model Reference

### ISO/IEC 25010 Characteristics
The system evaluates the following primary characteristics as defined by the standard:
1. **Functional Suitability**: Completeness and Correctness.
2. **Reliability**: Availability and Defect Density.
3. **Performance Efficiency**: Response Time and CPU Utilisation.
4. **Maintainability**: Test Coverage and Cyclomatic Complexity.

### ISO/IEC 25023 Metrics Table
The following metrics are selected for the evaluation process:

| Characteristic | Metric Name | Direction | Unit | Formula Summary |
| :--- | :--- | :--- | :--- | :--- |
| Functional Suitability | Functional Completeness | Higher | % | Implemented / Planned * 100 |
| Reliability | Availability Ratio | Higher | % | Uptime / (Uptime + Downtime) * 100 |
| Performance Efficiency | Response Time | Lower | ms | Avg end-to-end response time |
| Maintainability | Test Coverage Ratio | Higher | % | Tested LOC / Total LOC * 100 |

## 3. Implementation Details
* **OOP Principles**: Applied Encapsulation (private fields), Inheritance, and Method Overriding (toString).
* **Collections Framework**: Utilized `ArrayList` for dynamic lists of criteria and `HashMap` for categorizing software systems by type (Web, Mobile, etc.).
* **Normalization Formula**: 
  * If Higher is better: $score = 1 + \frac{measuredValue - minValue}{maxValue - minValue} \times 4$.
  * If Lower is better: $score = 5 - \frac{measuredValue - minValue}{maxValue - minValue} \times 4$.
* **Scoring**: All scores are clamped between 1.0 and 5.0 and rounded to the nearest 0.5.

## 4. Quality Labeling
System quality is categorized based on the following weighted average scores:
* **4.5 - 5.0**: Excellent Quality
* **3.5 - 4.4**: Good Quality
* **2.5 - 3.4**: Needs Improvement
* **1.0 - 2.4**: Poor Quality

## 5. How to Run
1. Navigate to the project directory.
2. Compile the project files:
   ```bash
   javac src/*.java
