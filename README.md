# College Bus Tracking System

## Overview
The College Bus Tracking System is a Java-based project that demonstrates how students can view bus location updates and estimated arrival times.

## Features
- Simulated GPS location updates for college buses
- Estimated time of arrival (ETA) calculation
- Distance calculation using the Haversine formula
- Thread-safe storage of bus location data
- Console-based demonstration

## Technologies Used
- Java 17 or later
- Java Collections Framework
- `ConcurrentHashMap`

## Project Structure
```
college-bus-tracking-system/
├── README.md
├── BusTrackingDemo.java
└── docs/
    └── College-Bus-Tracking-System-Project-Report.pdf
```

## How to Run
1. Install Java 17 or later.
2. Open a terminal in the project directory.
3. Compile the Java file:
   ```bash
   javac BusTrackingDemo.java
   ```
4. Run the program:
   ```bash
   java BusTrackingDemo
   ```

## Note
This project uses simulated GPS coordinates for demonstration. It does not connect to a live GPS device or provide real-time bus tracking.

## Future Enhancements
- Integrate a live GPS device or mobile GPS application.
- Develop a web or mobile interface for students.
- Add route management and notifications.
- Store bus and route details in a database.
