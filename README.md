# Python Programming for Real World Data Analytics and GUI Development

**Course:** SOFT40161 - Introduction to Computer Programming  
**Student:** Ved Hurry Rowjee  
**University:** Nottingham Trent University

## Overview

This project analyzes hotel booking demand datasets to identify key trends and patterns in the hospitality industry. The analysis uses Python programming techniques including data manipulation, visualization, and GUI development to provide insights into booking behaviors across two different hotel types.

## Dataset Information

The project uses the **Hotel Booking Demand Datasets** from ScienceDirect, covering bookings from two Portuguese hotels:

- **H1:** Resort hotel in the Algarve region
- **H2:** City hotel in Lisbon

**Data Collection Period:** 1st July 2015 - 31st August 2017

**Dataset Size:**

- H1 (Resort): 40,060 booking entries
- H2 (City): 79,330 booking entries
- Attributes: 32 different variables

**Data Source:** [Hotel booking demand datasets](https://www.sciencedirect.com/science/article/pii/S2352340918315191)


## Key Features

### 1. Extract, Transform, Load (ETL) Process
- Multi-source fallback mechanism for reliable data loading (GitHub → Dropbox → Local)
- Automatic hotel identifier column addition
- Data merging and preprocessing
- Processed data saved as pickle file for efficient reuse

### 2. Data Analysis
- Comprehensive exploration of booking patterns
- Statistical analysis of key variables
- Trend identification and insights

### 3. Visualization
- Interactive charts and graphs
- Visual representation of booking trends

## Dataset Variables

The dataset includes 32 attributes covering:

| Category | Variables |
|----------|-----------|
| **Booking Details** | Lead Time, Booking Changes, Reservation Status |
| **Guest Information** | Adults, Children, Babies, Country, Customer Type |
| **Room Details** | Room Type (Reserved/Assigned), ADR (Average Daily Rate) |
| **Stay Information** | Arrival Date, Duration (Weekend/Weekday nights) |
| **Operational** | Meal Plan, Deposit Type, Parking Spaces, Special Requests |
| **Booking Channel** | Distribution Channel, Market Segment, Travel Agency, Company |
| **Cancellation** | Is Canceled, Previous Cancellations, Previous Bookings |

## Technologies Used

- **Python 3.x**
- **Jupyter Notebook** - Interactive analysis and documentation
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computing
- **Matplotlib/Seaborn** - Data visualization
- **Tkinter** - For interactive application development