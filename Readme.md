# **Fitness Data Visualizer**

## **Overview**

The Fitness Data Visualizer is a web application designed to help users upload, analyze, and visualize their workout data from TCX (Training Center XML) files. It provides detailed insights into key performance metrics such as heart rate, speed, altitude, and estimated power output (wattage). The application is tailored to help users track their progress, understand their fitness levels, and set achievable goals.

## **Features**

* **TCX File Upload:** Easily upload your workout data from devices that export in the TCX format.  
* **Interactive Map:** View your workout route plotted on an interactive map.  
* **Comprehensive Charts:** Analyze your performance with dynamic charts for:  
  * Heart Rate (bpm)  
  * Speed (km/h)  
  * Altitude (m)  
  * Estimated Power (Wattage)  
* **Key Performance Indicators (KPIs):** Get a quick summary of your workout with key metrics:  
  * Average Wattage and Power-to-Weight Ratio (W/kg)  
  * Heart Rate Recovery  
  * Maximum Heart Rate  
  * Average Speed  
* **Personalized Fitness Assessment:** Receive an assessment of your current fitness level based on your power-to-weight ratio and heart rate recovery, with benchmarks tailored for a 50-year-old male cyclist.  
* **Goal Setting:** Get personalized goals to help you improve your fitness and advance to the next level.  
* **Shadow Run Comparison:** Save your workouts and compare them against past performances to visually track your improvement over time.  
* **Configurable Parameters:** Adjust physical parameters like your weight, bike weight, and coefficients for rolling resistance and aerodynamic drag to get a more accurate power calculation.

## **How to Use**

1. **Upload File:** Click the "Choose File" button to select a TCX file from your device.  
2. **Set Parameters:** Enter your current weight, the weight of your bike, and other physical parameters. Standard values are provided as a default.  
3. **Visualize Data:** Click the "Visualize Data" button to process the file and display your workout analysis.  
4. **Analyze:** Review your performance metrics, interactive charts, and fitness assessment.  
5. **Save & Compare (Optional):**  
   * Click "Save Run" to store your workout data.  
   * Use the "Shadow Runs" section to select a previously saved run and click "Compare Runs" to overlay it on your current workout's charts and map.

## **Technology Stack**

* **Frontend:** HTML, Tailwind CSS, JavaScript  
* **Charting:** Chart.js  
* **Mapping:** Leaflet.js  
* **Database (Prototype):** Firebase Firestore