Smart-EV-Charging-and-V2G-Integration-for-German-Solar-Households

Python simulation for German solar household EV energy management with unmanaged charging, smart charging, vehicle-to-grid operation, SOC tracking, PV self-consumption, peak demand reduction, CO2 emissions, battery degradation cost, V2G benefit analysis, and IEEE-style report outputs.

⚡ Smart EV Charging and V2G Integration for German Solar Households  
Python Matplotlib Pandas Research Germany EV Solar V2G

🌞 Project Overview  
This project presents a Python-based techno-economic simulation of smart EV charging and vehicle-to-grid integration for residential solar households in Germany.

The model analyzes rooftop solar PV generation, household electricity demand, EV charging demand, dynamic electricity pricing, grid import/export, EV state of charge, peak grid demand, CO2 emissions, battery degradation cost, and net V2G benefit.

The objective is to compare unmanaged charging, smart charging, and V2G strategies for German households and identify how EV flexibility can reduce energy cost, improve PV utilization, and support the electricity grid.

📌 Project Title  
Techno-Economic Analysis of Smart EV Charging and Vehicle-to-Grid Integration for German Solar Households

📊 System Architecture  
🌍 German City Solar Resource Assumption  
            ↓  
☀️ Rooftop PV Generation Model  
            ↓  
🏠 Residential Household Load Profile  
            ↓  
🚗 Electric Vehicle Charging Demand  
            ↓  
⚡ Hourly Energy Management Simulation  
       ↙                    ↘  
🔋 EV Battery SOC Control    🔌 Grid Import/Export  
       ↓                    ↓  
📉 Cost, Peak Demand, PV Self-Consumption, CO2 and V2G Benefit Analysis

🧠 Methodology  
📍 Munich, Berlin and Hamburg case studies  
☀️ Synthetic hourly rooftop PV generation profile  
🏠 Residential household load modeling  
🚗 EV daily driving and charging demand modeling  
🔋 EV state-of-charge tracking  
⚡ Unmanaged charging simulation  
🧠 Smart charging during low-price or high-PV hours  
🔁 V2G discharge during peak-price household demand  
💰 Annual electricity cost calculation  
📉 Peak grid demand reduction analysis  
🌱 CO2 emissions estimation  
🔋 Battery degradation cost calculation  
📊 Net V2G benefit after degradation analysis  

📁 Project Structure  
📦 smart-ev-charging-german-solar-households  
┣ 📜 smart_ev_v2g_german_households.py  
┣ 📜 smart_ev_v2g_german_households_results.csv  
┣ 📄 IEEE_Report_Smart_EV_V2G_German_Solar_Households.pdf  
┣ 🖼️ project_thumbnail_oihika_arpit.png  
┣ 📊 fig1_annual_cost.png  
┣ 📊 fig2_peak_grid_demand.png  
┣ 📊 fig3_munich_ev_power.png  
┣ 📊 fig4_munich_soc.png  
┣ 📊 fig5_munich_load_pv.png  
┣ 📊 fig6_v2g_benefit.png  
┗ 📜 README.md  

📈 Results and Visualizations  

💰 Annual Household Energy Cost  

⚡ Peak Grid Demand Comparison  

🚗 Munich EV Charging and V2G Power  

🔋 Munich EV State of Charge  

☀️ Munich Household Load and Solar PV Generation  

📊 Net V2G Benefit After Battery Degradation  

🔍 Key Results  

Metric	Result  
Case study cities	Munich, Berlin and Hamburg  
PV system size	6 kWp  
Annual household load	4500 kWh/year  
EV battery capacity	60 kWh  
EV target SOC	80%  
Charging strategies	Unmanaged, Smart Charging and V2G  
Best cost strategy	V2G  
Peak demand reduction	More than 50%  
Munich net V2G benefit	40.32 EUR/year  
Berlin net V2G benefit	39.66 EUR/year  
Hamburg net V2G benefit	28.94 EUR/year  

💡 Key Insights  
Smart charging reduces electricity cost by shifting EV charging to low-price and solar-rich hours.  
V2G provides additional value by discharging the EV battery during peak-price household demand.  
Peak grid demand is reduced by more than 50% compared with unmanaged charging.  
PV self-consumption improves when EV charging is coordinated with rooftop solar generation.  
Battery degradation cost is important for realistic V2G economic evaluation.  
Munich shows stronger solar performance due to higher PV yield assumptions.  
All strategies maintain average departure SOC close to the 80% target.  

⚙️ Technologies Used  
Python 🐍  
NumPy  
Pandas  
Matplotlib 📊  
CSV data analysis  
Hourly energy simulation  
Smart EV charging control  
Vehicle-to-grid modeling  
Solar PV household analysis  
Techno-economic assessment  

🚀 How to Run  
git clone https://github.com/your-username/smart-ev-charging-german-solar-households.git  
cd smart-ev-charging-german-solar-households  

pip install numpy pandas matplotlib  
python smart_ev_v2g_german_households.py  

📄 Report  
The IEEE-style project report is included:  

IEEE_Report_Smart_EV_V2G_German_Solar_Households.pdf  

The report contains:  

Abstract  
Introduction  
Methodology  
System assumptions  
Charging strategies  
Output graphs  
Key results  
Discussion  
Conclusion  
References  

🔮 Future Improvements  
Use real German SMARD electricity price data  
Use real weather and irradiance data for each city  
Integrate smart meter household load profiles  
Add stationary home battery storage  
Include dynamic network charges  
Add battery thermal degradation modeling  
Perform sensitivity analysis for tariff, PV size and EV battery size  
Build a Streamlit dashboard  
Extend the model for community solar neighborhoods  
Include distribution grid congestion analysis  

👨‍💻 Author  
Oihika Arpit  
Electronics & Communication Engineering  
Renewable Energy, Electric Vehicles, Smart Grid and Data Science Enthusiast  

📜 License  
This project is licensed under the MIT License.  

About  
A Python-based techno-economic simulation of smart EV charging and vehicle-to-grid integration for German solar households, featuring rooftop PV generation, household load modeling, EV SOC tracking, unmanaged charging, smart charging, V2G operation, peak demand reduction, CO2 emissions, degradation cost, net V2G benefit, and IEEE-style report outputs.  

        ↓  
✅ Smart EV Charging and V2G Optimization for German Solar Households
