# Student Absence Anomaly Detection System - GUI User Guide

## Table of Contents
1. [Overview](#overview)
2. [Getting Started](#getting-started)
3. [Configuration & Settings](#configuration--settings)
4. [Data Requirements](#data-requirements)
5. [Tab-by-Tab Guide](#tab-by-tab-guide)
6. [Understanding the Mathematics](#understanding-the-mathematics)
7. [Risk Level Interpretation](#risk-level-interpretation)
8. [Best Practices](#best-practices)
9. [Troubleshooting](#troubleshooting)

---

## Overview

The Student Absence Anomaly Detection System GUI is a comprehensive tool designed to help educators and administrators identify unusual attendance patterns that may indicate students are gaming the system, avoiding specific classes, or exhibiting other concerning behaviors.

### Key Capabilities
- **Single Day Analysis**: Analyze individual student attendance patterns
- **Batch Processing**: Process entire datasets automatically
- **School Comparison**: Compare attendance patterns across multiple schools
- **Statistical Testing**: Determine if differences between schools are statistically significant
- **Predictive Analysis**: Use regression models to identify risk factors
- **Interactive Visualizations**: Generate charts and graphs for better understanding
- **Database Integration**: Connect to SQL databases for real-time analysis

### What Makes This System Unique
Unlike simple attendance tracking, this system specifically identifies **strategic absence patterns** that suggest students are deliberately avoiding certain classes while maintaining plausible deniability. It focuses on:
- Non-consecutive absences (skipping specific periods)
- Middle-period avoidance (where tests often occur)
- Patterns that suggest coordination between students
- Attendance just under official absence thresholds

---

## Getting Started

### System Requirements
- Python 3.8 or higher
- Required libraries: pandas, numpy, matplotlib, seaborn, scikit-learn, scipy, statsmodels, tkinter

### Launching the Application
1. Open your terminal/command prompt
2. Navigate to the project directory
3. Activate your virtual environment: `source venv/bin/activate` (Linux/Mac) or `venv\Scripts\activate` (Windows)
4. Run the GUI: `python anomaly-detector-gui.py`

### Initial Setup
1. **Data Source**: Choose between CSV File or SQL Database
2. **Load Data**: Browse and select your attendance data file
3. **Configure Settings**: Adjust periods, thresholds, and risk levels
4. **Apply Settings**: Click "Apply Settings" to save your configuration

---

## Configuration & Settings

### Basic Configuration

#### Number of Periods
- **Range**: 5-8 periods
- **Default**: 8 periods
- **Purpose**: Matches your school's daily schedule

#### Anomaly Threshold
- **Range**: 0.1-1.0
- **Default**: 0.6
- **Purpose**: Minimum score needed to flag a pattern as anomalous
- **Guidance**: Lower values catch more patterns but may include false positives

### Risk Level Thresholds

The system uses a tiered approach to classify risk levels:

#### Medium Risk Threshold
- **Range**: 0.1-0.8
- **Default**: 0.3
- **Purpose**: Separates "None/Low" from "Medium" risk patterns

#### High Risk Threshold
- **Range**: 0.3-0.9
- **Default**: 0.6
- **Purpose**: Separates "Medium" from "High" risk patterns

#### Critical Risk Threshold
- **Range**: 0.5-1.0
- **Default**: 0.8
- **Purpose**: Identifies patterns requiring immediate intervention

### How Risk Levels Work
```
Score ≥ Critical Threshold → "Critical" (Immediate intervention)
Score ≥ High Threshold → "High" (Intervention recommended)
Score ≥ Medium Threshold → "Medium" (Monitor closely)
Score ≥ Anomaly Threshold → "Low" (Continue monitoring)
Score < Anomaly Threshold → "None" (No action needed)
```

---

## Data Requirements

### CSV File Format
Your attendance data must be in CSV format with the following structure:

```csv
date,school_id,student_id,period_1,period_2,period_3,period_4,period_5,period_6,period_7,period_8
2024-01-15,2,570035,1,1,1,1,1,0,1,0
2024-01-16,2,570035,1,1,1,1,1,1,1,0
```

### Column Requirements
- **date**: Date in any standard format (YYYY-MM-DD, MM/DD/YYYY, etc.)
- **school_id**: Unique identifier for each school
- **student_id**: Unique identifier for each student
- **period_X**: Attendance for each period where:
  - **1** = Present
  - **0** = Absent

### Supported Data Values
The system accepts various formats for attendance data:
- **Present**: 1, true, present, p, yes, y
- **Absent**: 0, false, absent, a, no, n

### Data Quality Tips
- Ensure consistent date formatting across all records
- Use the same student_id format throughout your dataset
- Verify that all required periods are included
- Check for missing or incomplete records

---

## Tab-by-Tab Guide

### 1. Single Day Analysis

**Purpose**: Analyze one student's attendance pattern for a specific day

**How to Use**:
1. Enter or select a **Student ID** from the dropdown
2. Enter or select a **Date** from the dropdown
3. Check the boxes for periods when the student was **PRESENT**
4. Click **Analyze Day**

**Features**:
- **Auto-completion**: Student ID and date dropdowns populate from loaded data
- **Smart filtering**: Date options update based on selected student
- **Validation**: System checks if student/date exists in your data
- **Manual input**: Works even without loaded data for hypothetical scenarios

**Results Include**:
- Anomaly score and risk level
- Pattern type identification
- Specific recommendations
- Threshold values used in analysis

### 2. Batch Analysis

**Purpose**: Process large datasets automatically

**How to Use**:
1. Ensure your data is loaded
2. Set filters (optional):
   - School ID filter
   - Student ID filter
   - Anomaly-only filter
   - Minimum score filter
3. Click **Run Batch Analysis**
4. Review results in the data preview table
5. Click **Export Results** to save findings

**Features**:
- Real-time progress updates
- Configurable filtering options
- Export functionality
- Sortable results table

### 3. School Comparison

**Purpose**: Compare attendance patterns across multiple schools

**How to Use**:
1. Click **Generate School Report** to create summary statistics
2. Review the school summary table
3. Click **Compare Schools** to generate visualization
4. Analyze the comparison chart

**Features**:
- **School Summary Table**: Shows students, anomaly rates, average scores, and risk levels
- **Visualization**: Bar chart comparing anomaly rates across schools
- **District Average Line**: Shows overall district performance
- **Risk Level Classification**: Uses your configured thresholds

### 4. Statistical Testing

**Purpose**: Determine if differences between schools are statistically significant

**How to Use**:
1. Set your significance level (α)
2. Click **Run Statistical Test**
3. Review the comprehensive statistical report

**Features**:
- **Test Selection**: Automatically chooses appropriate statistical test
- **Multiple Comparisons**: Pairwise comparisons between schools
- **Effect Size**: Measures practical significance
- **Detailed Report**: Includes all statistical parameters

### 5. Predictive Analysis

**Purpose**: Use regression models to identify risk factors

**How to Use**:
1. Select target variable (anomaly_score or is_anomaly)
2. Choose model type (Linear, Logistic, Random Forest)
3. Click **Train Model**
4. Review feature importance and model performance
5. Use **Predict Risk** to analyze new patterns

**Features**:
- **Real Data Training**: Uses your actual attendance data
- **Feature Importance**: Shows which factors predict anomalies
- **Model Performance**: Provides accuracy estimates
- **Pattern Prediction**: Test hypothetical attendance patterns

### 6. Visualizations

**Purpose**: Generate various charts and graphs for better understanding

**Visualization Types**:

#### Student Pattern
- **Purpose**: Shows one student's attendance over time as a heatmap
- **How to Use**: Select "student_pattern", enter Student ID, click "Generate"
- **Features**: Color-coded heatmap, readable date labels, real data visualization

#### Anomaly Distribution
- **Purpose**: Shows distribution of anomaly scores across your dataset
- **Features**: Histogram with threshold line, statistics overlay

#### Feature Importance
- **Purpose**: Shows which periods have the most absences
- **Features**: Horizontal bar chart, actual data analysis

### 7. Database Management

**Purpose**: Connect to SQL databases for real-time analysis

**How to Use**:
1. Select "SQL Database" as data source
2. Click **Database Settings** to configure connection
3. Enter connection details (host, database, username, password)
4. Test connection and save settings
5. Build and execute queries using the query builder

**Features**:
- **Query Builder**: Visual interface for building SQL queries
- **Real-time Connection**: Live database connectivity
- **Flexible Queries**: Support for complex filtering and analysis

---

## Understanding the Mathematics

This section explains the mathematical processes used to detect anomalies. While the math is sophisticated, the concepts are designed to be understandable without a mathematics degree.

### Core Concept: What Makes a Pattern Anomalous?

The system identifies patterns that suggest **strategic behavior** rather than random or illness-related absences. Key indicators include:

1. **Non-consecutive absences** (skipping every other period)
2. **Middle-period focus** (avoiding periods 3-6 where tests often occur)
3. **Calculated spacing** (patterns that seem too deliberate to be coincidental)

### Anomaly Score Calculation

The system calculates anomaly scores using a multi-step process:

#### Step 1: Basic Scoring
For each attendance record, the system calculates a base score:

```
If 0 absences:     Score = 0.0
If 1 absence:      Score = 0.15
If 2 absences:     Score = 0.25 (consecutive) or 0.45 (non-consecutive)
If 3+ absences:    Score = 0.4 to 1.0 (depends on pattern)
```

#### Step 2: Non-Consecutive Penalty
The system checks if absences are **non-consecutive** (not adjacent periods):

- **Example**: Periods 2, 4, 6 absent = Non-consecutive (high penalty)
- **Example**: Periods 2, 3, 4 absent = Consecutive (lower penalty)

**Why This Matters**: Non-consecutive absences suggest deliberate period selection rather than illness.

#### Step 3: Period Position Weighting
Different periods receive different weights:

- **Early Periods (1-2)**: Weight = 1.0 (normal)
- **Middle Periods (3-6)**: Weight = 1.2 (higher concern)
- **Late Periods (7-8)**: Weight = 1.0 (normal)

**Reasoning**: Middle periods often contain core academic content and assessments.

#### Step 4: Pattern Complexity
The system considers:
- **Spread**: How far apart absences are across the day
- **Frequency**: How often similar patterns occur
- **Consistency**: Whether patterns repeat over time

### Risk Level Classification

Once an anomaly score is calculated, the system classifies risk using your configured thresholds:

#### Mathematical Formula
```
Risk Level = {
    "Critical" if score ≥ critical_threshold
    "High" if score ≥ high_threshold
    "Medium" if score ≥ medium_threshold
    "Low" if score ≥ anomaly_threshold
    "None" if score < anomaly_threshold
}
```

#### Example Calculation
For a student absent in periods 2, 4, and 6:

1. **Base Score**: 3 absences, non-consecutive → 0.6
2. **Position Weight**: Middle periods → +0.1
3. **Pattern Penalty**: Perfect spacing → +0.2
4. **Final Score**: 0.9

With default thresholds (0.8 for critical), this would be **Critical Risk**.

### Statistical Analysis

For multi-school comparisons, the system uses statistical tests:

#### ANOVA (Analysis of Variance)
**Purpose**: Determines if differences between schools are statistically significant

**Process**:
1. Calculate mean anomaly scores for each school
2. Compare variance within schools vs. between schools
3. Generate p-value indicating significance

**Interpretation**:
- **p < 0.05**: Significant difference exists
- **p ≥ 0.05**: No significant difference found

#### Effect Size (Cohen's d)
**Purpose**: Measures practical significance of differences

**Formula**: `d = (mean1 - mean2) / pooled_standard_deviation`

**Interpretation**:
- **d < 0.2**: Small effect
- **d = 0.2-0.8**: Medium effect
- **d > 0.8**: Large effect

### Regression Analysis

The system uses regression to identify which factors predict anomalies:

#### Feature Engineering
The system creates features from attendance data:
- **Total Absences**: Count of absent periods
- **Early Period Absences**: Absences in periods 1-2
- **Middle Period Absences**: Absences in periods 3-6
- **Late Period Absences**: Absences in periods 7-8
- **Non-consecutive Gaps**: Number of gaps between absent periods

#### Model Types

**Linear Regression**: Predicts anomaly scores
- **Formula**: `Score = β₀ + β₁(feature1) + β₂(feature2) + ... + ε`
- **Output**: Continuous score 0-1

**Logistic Regression**: Predicts anomaly probability
- **Formula**: `P(anomaly) = 1 / (1 + e^(-z))` where `z = β₀ + β₁x₁ + β₂x₂ + ...`
- **Output**: Probability 0-1

**Random Forest**: Complex pattern recognition
- **Process**: Creates multiple decision trees, averages results
- **Advantage**: Captures non-linear relationships

### Practical Example

Let's walk through a complete example:

**Student**: ID 570035, Date: 2024-01-15
**Attendance**: Present in periods 1, 3, 5, 7, 8; Absent in periods 2, 4, 6

#### Step-by-Step Calculation:
1. **Absence Count**: 3 periods (2, 4, 6)
2. **Non-consecutive Check**: Yes (gaps between absences)
3. **Base Score**: 0.6 (for 3 non-consecutive absences)
4. **Position Weight**: +0.1 (middle periods involved)
5. **Pattern Penalty**: +0.2 (perfect every-other pattern)
6. **Final Score**: 0.9

#### Risk Assessment:
- **Score**: 0.9
- **Risk Level**: Critical (≥ 0.8)
- **Recommendation**: Immediate intervention
- **Pattern Type**: Scattered Non-consecutive

This mathematical approach ensures that the system identifies genuinely concerning patterns while minimizing false positives from legitimate absences.

---

## Risk Level Interpretation

### Risk Level Meanings

#### None (Score < Anomaly Threshold)
- **Interpretation**: Normal attendance pattern
- **Action**: Continue regular monitoring
- **Examples**: Single absence, consecutive absences from illness

#### Low (Score ≥ Anomaly Threshold, < Medium Threshold)
- **Interpretation**: Minor attendance concern
- **Action**: Informal check-in with student
- **Examples**: Occasional single-period absence, minor pattern

#### Medium (Score ≥ Medium Threshold, < High Threshold)
- **Interpretation**: Pattern may indicate developing issues
- **Action**: Monitor closely, consider intervention
- **Examples**: Two non-consecutive absences, middle-period focus

#### High (Score ≥ High Threshold, < Critical Threshold)
- **Interpretation**: Clear anomalous pattern suggesting intentional avoidance
- **Action**: Intervention recommended, investigate causes
- **Examples**: Three strategic absences, consistent avoidance patterns

#### Critical (Score ≥ Critical Threshold)
- **Interpretation**: Severe attendance issue requiring immediate action
- **Action**: Urgent intervention, comprehensive assessment
- **Examples**: Extensive strategic patterns, systematic gaming

### Pattern Types

#### Perfect Attendance
- **Description**: No absences
- **Concern Level**: None
- **Action**: Positive recognition

#### Single Absence
- **Description**: One period absent
- **Concern Level**: Low
- **Action**: Normal monitoring

#### Consecutive Absences
- **Description**: Adjacent periods absent (illness pattern)
- **Concern Level**: Low to Medium
- **Action**: Verify legitimate reason

#### Non-consecutive Absences
- **Description**: Scattered absences with gaps
- **Concern Level**: Medium to High
- **Action**: Investigate pattern

#### Scattered Non-consecutive
- **Description**: Multiple non-consecutive absences
- **Concern Level**: High to Critical
- **Action**: Immediate intervention

#### Block Absence
- **Description**: Large consecutive block of absences
- **Concern Level**: Medium (likely legitimate)
- **Action**: Verify documentation

### Contextual Factors to Consider

#### Legitimate Reasons for Patterns
- **Medical appointments**: Often scheduled during specific periods
- **Transportation issues**: May affect first or last periods
- **Family circumstances**: Could create consistent patterns
- **School policies**: May influence student behavior

#### Red Flags for Strategic Avoidance
- **Test day patterns**: Consistent absences on assessment days
- **Subject-specific patterns**: Avoiding particular class periods
- **Peer coordination**: Multiple students with similar patterns
- **Threshold gaming**: Staying just under official limits

---

## Best Practices

### 1. Data Quality Management

#### Before Analysis
- **Verify Data Format**: Ensure consistent date formatting and period numbering
- **Check Completeness**: Identify missing records or periods
- **Validate Entries**: Look for impossible values (negative periods, future dates)
- **Standardize IDs**: Use consistent student and school ID formats

#### During Analysis
- **Start Conservative**: Begin with higher thresholds and adjust downward
- **Review Samples**: Manually check a few high-risk cases to validate system accuracy
- **Consider Context**: Always review results in light of known circumstances
- **Document Decisions**: Keep records of threshold adjustments and reasons

### 2. Threshold Configuration

#### Initial Setup
- **Default Values**: Start with system defaults (0.6 anomaly, 0.3/0.6/0.8 risk levels)
- **Gradual Adjustment**: Make small changes (0.1-0.2) and observe results
- **School-Specific**: Consider different thresholds for different schools
- **Seasonal Adjustment**: Account for variations throughout the school year

#### Optimization Process
1. **Run Analysis**: Process your data with default settings
2. **Review Results**: Look at high-risk cases manually
3. **Adjust Thresholds**: Increase if too many false positives, decrease if missing patterns
4. **Validate Changes**: Re-run analysis and review new results
5. **Document Settings**: Record final thresholds and rationale

### 3. Intervention Strategies

#### Risk-Based Approach
- **Critical/High**: Immediate intervention with counselor/administrator
- **Medium**: Teacher check-in or phone call home
- **Low**: Continue monitoring with periodic review
- **None**: Regular attendance tracking only

#### Pattern-Based Responses
- **Non-consecutive**: Investigate potential gaming, address underlying issues
- **Consecutive**: Verify legitimate reasons, offer support if needed
- **Middle-period**: Check for test anxiety or subject-specific issues
- **Consistent**: Look for systemic problems (transportation, family issues)

### 4. Privacy and Ethics

#### Data Security
- **Access Control**: Limit system access to authorized personnel only
- **Data Encryption**: Protect sensitive student information
- **Regular Backups**: Maintain secure copies of analysis results
- **Audit Trail**: Track who accessed what information when

#### Ethical Use
- **Support, Not Punishment**: Use findings to help students, not discipline them
- **Bias Awareness**: Be conscious of potential algorithmic bias
- **Transparency**: Explain the system to students and families
- **Due Process**: Allow students to explain patterns before taking action

### 5. Continuous Improvement

#### Regular Review
- **Monthly Analysis**: Review system performance and threshold effectiveness
- **Quarterly Adjustments**: Make seasonal adjustments as needed
- **Annual Evaluation**: Comprehensive review of system effectiveness
- **Feedback Integration**: Incorporate insights from interventions

#### System Enhancement
- **Feature Requests**: Document desired improvements
- **Data Integration**: Connect with other student information systems
- **Training Updates**: Keep staff current on system capabilities
- **Success Tracking**: Monitor intervention outcomes

---

## Troubleshooting

### Common Issues and Solutions

#### Data Loading Problems

**Issue**: "File not found" error
- **Solution**: Check file path and ensure file exists
- **Prevention**: Use the Browse button to select files

**Issue**: "No data found for student" error
- **Solution**: Verify student ID exists in loaded data
- **Check**: Use dropdown to see available student IDs

**Issue**: "Date not found" error
- **Solution**: Verify date format and student-specific dates
- **Check**: Use date dropdown to see available dates

#### Analysis Issues

**Issue**: No anomalies detected
- **Solution**: Lower the anomaly threshold (try 0.4-0.5)
- **Check**: Review data for actual patterns

**Issue**: Too many false positives
- **Solution**: Increase anomaly threshold (try 0.7-0.8)
- **Check**: Review risk level thresholds

**Issue**: System runs slowly
- **Solution**: Process data in smaller batches
- **Check**: Consider filtering by date range or school

#### Visualization Problems

**Issue**: Charts not displaying
- **Solution**: Ensure data is loaded and analysis is complete
- **Check**: Try different visualization types

**Issue**: X-axis dates unreadable
- **Solution**: System automatically limits labels to 10 dates
- **Check**: Verify you're using recent system version

**Issue**: Empty visualizations
- **Solution**: Check that selected student has data
- **Check**: Verify date range includes attendance records

#### Configuration Issues

**Issue**: Threshold changes not taking effect
- **Solution**: Click "Apply Settings" after making changes
- **Check**: Re-run analysis after configuration changes

**Issue**: Risk levels seem wrong
- **Solution**: Verify threshold ordering (medium < high < critical)
- **Check**: Ensure thresholds are appropriate for your data

### Performance Optimization

#### For Large Datasets
- **Batch Processing**: Process data in chunks of 1000-5000 records
- **Date Filtering**: Analyze specific date ranges rather than entire datasets
- **School Filtering**: Process one school at a time for very large districts
- **Export Results**: Save results to avoid re-processing

#### Memory Management
- **Close Unused Tabs**: Reduce memory usage by closing unnecessary browser tabs
- **Regular Restart**: Restart the application periodically with very large datasets
- **System Resources**: Ensure adequate RAM for your dataset size

### Getting Help

#### Error Messages
- **Read Carefully**: Error messages often contain specific solutions
- **Check Logs**: Review console output for detailed error information
- **Document Issues**: Note exact error messages and steps to reproduce

#### System Validation
- **Test with Sample Data**: Verify system works with small, known datasets
- **Compare Manual Calculation**: Spot-check a few results manually
- **Peer Review**: Have colleagues review your threshold settings

#### Support Resources
- **Documentation**: Review this guide and inline help text
- **Code Comments**: Check source code for technical details
- **Community**: Consult with other users in your organization

---

## Conclusion

The Student Absence Anomaly Detection System provides a powerful tool for identifying concerning attendance patterns while maintaining focus on student support rather than punishment. By understanding the mathematical foundations, properly configuring thresholds, and following best practices, you can effectively use this system to improve student outcomes.

Remember that this system is a tool to support human judgment, not replace it. Always consider the full context of a student's situation when interpreting results and planning interventions.

For the most effective use:
1. Start with conservative settings and adjust based on experience
2. Always validate high-risk cases manually
3. Focus on patterns that suggest strategic avoidance
4. Use findings to provide support, not punishment
5. Regularly review and adjust your approach

The goal is to identify students who need additional support while maintaining trust and focusing on positive outcomes for all students.