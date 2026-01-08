# ☄️ Near-Earth Asteroids Data Analysis

## 📌 Project Description
This project retrieves and analyzes **Near-Earth Object (NEO)** data using NASA’s public API.  
The program collects real-time asteroid information and organizes it into a structured dataset using **Pandas** for further analysis and storage.

---

## 🔗 Data Source
The data is fetched from the **NASA Near Earth Object Web Service (NeoWs)** API, which provides detailed information about asteroids that pass close to Earth.

---

## 📁 Source Code
The full implementation of this project is available in the following file:

### [Data-Gathering-with-API-Checkpoint.ipynb](Data-Gathering-with-API-Checkpoint.ipynb)
### [The finale csv file 'Asteroid.csv'](Asteroid.csv)

---

## 📊 Data Collected
For each asteroid, the program extracts and stores:

- **Asteroid ID**
- **Asteroid Name**
- **Minimum Estimated Diameter (km)**
- **Absolute Magnitude**
- **Relative Velocity (km/s)**

---

## 🧠 What This Project Demonstrates
This project helps practice:

- Working with **REST APIs**
- Sending HTTP requests using `requests`
- Parsing **JSON** responses
- Creating and managing **Pandas DataFrames**
- Iterating through nested data structures
- Exporting data to a **CSV file**

---

## 📈 Output
- A Pandas DataFrame containing near-earth asteroid data  
- A CSV file named **`Asteroid.csv`** for offline analysis and reuse  

---

## 🎯 Learning Outcome
This project demonstrates how Python can be used to integrate external APIs with data analysis tools like Pandas, making it ideal for real-world data collection and exploration tasks.
