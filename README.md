# Ransomware Anomaly Detection project

A Python console application designed to identify ransomware anomalies by parsing Windows Sysmon
Event Logs using the win32evtlog module, and utilizing an Event ID nominal attribute matrix to facilitate algorithmic
detection and implemented Matplotlib to create comprehensive data visualization models. Integrated advanced anomaly detection algorithms, using K-Means Clustering, K-NN, and
LocalOutlierFactor, leading to the development of a custom Dissimilarity String Comparison algorithm. Implemented Python REST APIs using object serialization to optimize model persistence and state management

File structure:
- Trained models - Contains models that were trainined using four different 
    thresholds: 0.8, 0.85, 0.9, and 0.95.
    Trained models should only be used for testing. New models should be created on the device the application is running on.
- RAD.py - The primary driver code for the application. Use "python RAD.py -h" to 
    see usage
- DataStructureDefinition.py - Pulls in the Sysmon Archive logs, parses them, and
    passes the data to the algorithm for analysis
- DissimilarityAlgorithm.py - Analyzes the Sysmon Archive log events and, if the option 
    is selected, returns a prediction of whether each event is considered an
    anomaly.
- KeyValues.py - Contains a definition for which attributes of each Event ID are 
    considered relevant. This can be modified to include or exclude attributes for fine-tuning the algorithm.
- SysmonConfig - Contains the executable, configuration, and instructions for 
    setting up the Sysmon application for creating logs to be parsed using the 
    application.

Installation guide:
1. Install Sysmon using instructions in SysmonConfig > Sysmon_Instructions.pdf
2. Train model on Sysmon Archive files using 'python RAD.py'
3. Generate predictions using 'python RAD.py -p'

note - If program is not run as admin it will request admin rights and run in a new window

Program usage: 
  -i (input path) -> Use provided log location instead of default
  -p              -> Return a prediction of the events analyzed
  -s              -> Do not delete log files after analyzing them
  -f (input file) -> Only analyze the file given
  -a              -> Analyze all logs files in the target folder (not recommended)
