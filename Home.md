# CellPulse Distributed Telemetry

CellPulse is a system that watches simulated 5G mobile network cells in real time and uses machine learning to detect cells that are behaving abnormally. 

## The Problem
Mobile Networks are huge, a phone needs to connect to an Antenna Mast (the Site), each mast has several antennas covering large areas (Cells). An operator runs thousands of Cells. 

Each Cell constantly measures its own 'health'. These measurements are called KPIs (Key Performance Indicators). That includes: 
* How many phones are connected 
* How busy each cell is
* How fast the data is flowing 
* How often connections are dropping 

Nobody can watch thousands of cells. So these measurements are sent to one central place to be monitored. This is called Telemetry. 

Monitoring cells can help find issues and raise alarms. One could have a fixed threshold as their usual alarm rule, however this is not reliable with larger systems and complex data. It fails in several ways:
* The "normal" depends on the situation. Example, a cell being busy at rush hour is normal but at non rush hour times it is unusual. 
* Such cases cause too many false alarms. Thousands of cells x several KPIs = thousands of rules to add. 
* Problems that only show up in combination. Each number can look fine on its own however what makes it unusual is the combination which is difficult to set up in rules
* Slow degradation. A value creeping up a little each day but never crosses the line. 

## The Idea
Instead of humans writing rules about what is bad you can set up an Anomaly Detector. It learns what the "normal" is from the data and flags anything that deviates from it. 

CellPulse compares three detectors:
1. A Statistical baseline: How far is this value from its recent normal? 
2. A Classical ML model: Isolates anomalies using an unsupervised learning algorithm (Isolation Forest)
3. A Deep Learning model: Learns to efficiently encode unlabeled data (Autoencoder)

## Why simulated cells?
* Real operator data is confidential and not publicly available 
* Simulation lets us break cells on purpose and record a "ground truth" which helps in the evaluation of the model. The detector never sees the "ground truth" to avoid data leakage
* Limitation: Simulated data can be easier than real world data. To better this limitation the models are also tested on the Numenta Anomaly Benchmark dataset

## How it works (the journey of one measurement)
  ```
agent ──gRPC──► collector ◄──pulls── Prometheus ──► Grafana
  │                                     │  ▲
  │                                     ▼  │
  │                                   detector
  ▼                                     │
ground truth ──────► evaluation ◄───────┘
  ```

1. Agent: A program that pretends to be a site. Every second it generates KPIs for each of its cells and packs them into a batch.
2. Collector: Receives batches from all agents over gRPC. Both sides use an agreed data format defined in the .proto file.
3. Prometheus: A ready-made database for numbers that change over time (time series). Every 5 seconds it pulls the latest numbers from the collector and stores them, building up the history.
4. Grafana: Draws live dashboards from Prometheus 
5. Detector: Reads the recent history from Prometheus and gives each cell an anomaly score (low --> high) and sends its results back so Grafana can show them.
6. Evaluation: Separately compares the detector’s flags against the ground truth.

Everything runs in Docker containers, so the whole system starts with one command on any computer.

## How the detectors are graded
* Precision: When it raised an alarm, was it right? (Of all alarms, how many were real faults?)
* Recall: Of all the real faults, how many did it catch?
* Detection delay: How quickly did it notice?

## How is CellPulse built
* Research on 5G cells and how they produce KPIs and what constitutes a failed cell
* Build the simulator with fault injection and ground truth
* Develop and compare the detectors offline
* Build the live pipeline in Docker
* Run the detector live
* Evaluate honestly, on simulated and real data, including where the models fail

# Documentation 
* 5G KPIs and fault types
* Architecture
* API contract (the .proto file)
* Development workflow
* Running the stack
* CI/CD and GitHub automation
* ML models and evaluation


