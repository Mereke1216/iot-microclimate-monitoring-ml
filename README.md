
# Intelligent IoT System for Indoor Microclimate Monitoring, Forecasting and Protection

**Discipline:** IoT and ML (Master's Final Examination Project)  
**Student:** Onlasyn Mereke (Group AI-261M)  
**Instructor:** Daurenbayeva N.A.  

## Repository Contents
* `IoT_Microclimate_Pipeline.ipynb` — Complete reproducible pipeline covering data ingestion (MQTT + SQLite), preprocessing, ML forecasting (15/30/60 min), sensor fault detection, HVAC control simulation (Threshold, PID, MPC), and MQTT cybersecurity.
* `requirements.txt` — Python dependencies.

## Dataset Acquisition
The raw dataset (`rpi_23_reg_with_IAQ.csv`) exceeds GitHub's 25 MB browser upload limit and is hosted on Kaggle under a public domain license:
* **Dataset:** Indoor Sensor-Based IAQ and Environmental Dataset
* **Download link:** https://www.kaggle.com/datasets/zoya77/indoor-sensor-based-iaq-and-environmental-dataset
* **License:** CC0 1.0 Universal (Public Domain)

## Execution Instructions
1. Clone or download this repository into a local folder.
2. Install the required Python libraries:
   ```bash
   pip install -r requirements.txt
