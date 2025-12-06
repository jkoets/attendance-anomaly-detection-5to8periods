# Student Absence Anomaly Detection System

A GUI tool for identifying unusual attendance patterns that may indicate students are strategically avoiding specific classes or gaming the system.

![Application Screenshot](Screenshot.png)

## Overview

Unlike simple attendance tracking, this system identifies **strategic absence patterns** such as:
- Non-consecutive absences (skipping specific periods)
- Middle-period avoidance (where tests often occur)
- Patterns suggesting deliberate class avoidance
- Attendance just under official absence thresholds

## Key Features

- **Single Day Analysis** - Analyze individual student attendance patterns
- **Batch Processing** - Process entire datasets automatically
- **School Comparison** - Compare attendance patterns across multiple schools
- **Statistical Testing** - Determine if differences are statistically significant
- **Predictive Analysis** - Use regression models to identify risk factors
- **Interactive Visualizations** - Charts and graphs for better understanding
- **Database Integration** - Connect to SQL databases for real-time analysis

## Quick Start

### Requirements

- Python 3.8 or higher
- Dependencies listed in `requirements.txt`

### Installation

1. Clone or download this repository
2. Navigate to the project directory
3. Create a virtual environment (recommended):
   ```bash
   python -m venv venv
   ```
4. Activate the virtual environment:
   - Windows: `venv\Scripts\activate`
   - Linux/Mac: `source venv/bin/activate`
5. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

### Running the Application

```bash
python anomaly-detector-gui.py
```

## Data Format

Your attendance data should be in CSV format with the following structure:

```csv
date,school_id,student_id,period_1,period_2,period_3,period_4,period_5,period_6,period_7,period_8
2024-01-15,2,570035,1,1,1,1,1,0,1,0
2024-01-16,2,570035,1,1,1,1,1,1,1,0
```

**Column Requirements:**
- `date` - Date in any standard format
- `school_id` - Unique school identifier
- `student_id` - Unique student identifier
- `period_X` - Attendance for each period (1 = Present, 0 = Absent)

## Risk Levels

The system classifies patterns into five risk levels:

| Risk Level | Description | Action Required |
|------------|-------------|-----------------|
| **None** | Normal attendance pattern | Continue monitoring |
| **Low** | Minor attendance concern | Informal check-in |
| **Medium** | Developing pattern | Monitor closely |
| **High** | Clear anomalous pattern | Intervention recommended |
| **Critical** | Severe attendance issue | Immediate action required |

## Configuration

### Basic Settings

- **Number of Periods** (5-8): Match your school's daily schedule
- **Anomaly Threshold** (0.1-1.0): Minimum score to flag a pattern
- **Risk Thresholds**: Configure medium (0.3), high (0.6), and critical (0.8) levels

### How It Works

The system calculates anomaly scores based on:

1. **Absence Count** - Number of periods missed
2. **Non-Consecutive Penalty** - Higher scores for scattered absences
3. **Period Position** - Middle periods weighted more heavily
4. **Pattern Complexity** - Spacing and consistency of absences

**Example**: A student absent in periods 2, 4, and 6 (non-consecutive, middle periods) receives a higher score than one absent in periods 1, 2, and 3 (consecutive, early periods).

## Main Features

### 1. Single Day Analysis
Analyze one student's attendance for a specific day with auto-completion and validation.

### 2. Batch Analysis
Process large datasets with customizable filters and export results to CSV.

### 3. School Comparison
Compare attendance patterns across schools with visualizations and summary statistics.

### 4. Statistical Testing
ANOVA and effect size analysis to determine if school differences are significant.

### 5. Predictive Analysis
Train machine learning models (Linear/Logistic Regression, Random Forest) to identify risk factors.

### 6. Visualizations
- Student attendance heatmaps over time
- Anomaly score distributions
- Feature importance analysis
- School comparison charts

### 7. Database Management
Connect to SQL databases (MySQL, PostgreSQL, SQL Server) with visual query builder.

## Best Practices

1. **Start Conservative** - Begin with higher thresholds and adjust based on results
2. **Validate Manually** - Review high-risk cases to ensure accuracy
3. **Consider Context** - Account for legitimate reasons (medical appointments, transportation)
4. **Focus on Support** - Use findings to help students, not punish them
5. **Regular Review** - Adjust thresholds seasonally and review system performance

## Pattern Types

- **Perfect Attendance** - No absences (None)
- **Single Absence** - One period absent (Low)
- **Consecutive Absences** - Adjacent periods, likely illness (Low-Medium)
- **Non-consecutive Absences** - Scattered with gaps (Medium-High)
- **Scattered Non-consecutive** - Multiple strategic absences (High-Critical)

## Documentation

For comprehensive documentation including:
- Detailed mathematical explanations
- Step-by-step feature guides
- Troubleshooting tips
- Privacy and ethical considerations

See [gui-user-guide.md](gui-user-guide.md)

## Privacy & Ethics

This system is designed to **support students**, not punish them. Always:
- Limit access to authorized personnel
- Protect sensitive student information
- Explain the system to students and families
- Allow students to explain patterns before taking action
- Be conscious of potential algorithmic bias

## Troubleshooting

**No anomalies detected?** Lower the anomaly threshold (try 0.4-0.5)

**Too many false positives?** Increase the anomaly threshold (try 0.7-0.8)

**System running slowly?** Process data in smaller batches or filter by date range

**Charts not displaying?** Ensure data is loaded and analysis is complete

## License

This tool is designed for educational institutions to improve student support and outcomes.

## Support

For detailed help, consult the [comprehensive user guide](gui-user-guide.md) or review inline help text within the application.

By Josh Koets (the AI guy)
July 2025