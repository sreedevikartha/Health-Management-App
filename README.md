**Health Management App**

A simple and user-friendly Python-based health tracking application that helps users monitor their daily nutrition intake and water consumption.
This app is built using NiceGUI, Pandas, and JSON/CSV files for data storage.

 **Features**
 **Nutrition Tracker**

Select food items from a predefined menu (toddler_menu_500.csv)

Automatically calculates:

Calories

Protein

Carbohydrates

Fats

Logs your nutrition data in daily_log.json

** Water Tracker**

Track how many glasses of water you drink

Automatically computes total water intake

Stores daily progress

**Daily Logging**

All daily data is stored in a JSON file

Can reset and start fresh every day

 **Visual UI (NiceGUI)**

Clean interactive interface

Dropdowns, buttons, and tables for easy use

**Tech Stack**
Component	Description
Python	Core programming language
NiceGUI	Web-based UI interface
Pandas	Data reading/processing
JSON	Daily log storage
CSV	Menu data
 **Project Structure**
health_app/
│
├── # Nutrition_and_water_tracker.py   # Main app
├── toddler_menu_500.csv               # Food menu data
├── daily_log.json                     # Auto-generated log
├── README.md                          # Documentation

🚀 How to Run
1. Install dependencies
pip install nicegui pandas

2. Run the app
python "# Nutrition_and_water_tracker.py"

3. Open in browser

If NiceGUI doesn’t auto-open:

http://localhost:8080

🌟 Future Enhancements

Add user login

Add charts for the daily summary

Add BMI/BMR calculator

Export weekly/monthly reports

Improve mobile UI

Cloud sync

 **Use Cases**

Parents tracking toddler nutrition

Adults tracking water intake

People with busy schedules

Simple daily health logging
