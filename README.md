<p align="center">
  <img src="./SoS_Threat_Model_LOGO.png" alt="SoS Threat Model Logo" width="300">
</p>

<h1 align="center">Threat Event Database</h1>

<p align="center">SoS Threat Model</p>

<p align="center">
  by <strong>Shiliang Ao</strong> (Harbin Institute of Technology)<br>
  <strong>&amp; Antiy Technology Group Co., Ltd.</strong>
</p>

## Overview

This database contains analyses of 47 representative threat events. The study reconstructs the events at the tactical and technical levels using the MITRE ATT&CK framework and examines the propagation of threat effects using our proposed threat transmission modeling methodology.

The analyses are represented through ATT&CK-based diagrams and threat transmission sequence diagrams, providing a basis for the characterization and statistical analysis of event elements.

## Dataset Structure

Each threat event is organized in an independent directory containing the following materials:

| Item | Format | Description |
| --- | --- | --- |
| Supporting research and reports | PDF | Publications and reports consulted during the event analysis, stored in the `Support_Research_or_Report` subdirectory. |
| ATT&CK analysis diagram | PNG | A visual mapping of the tactics and techniques identified during the analysis. |
| Threat transmission diagram | PNG | A representation of threat propagation, affected assets, associated impacts, and changes in asset states. |
| Structured event data | JSON | A machine-readable representation of the event for use with our threat transmission characterization software. |

## Threat Transmission Characterization Software

We have developed threat transmission characterization software to support the construction of a knowledge base for the structured description of threat events. The JSON files in this database are intended to configure the corresponding event representations within the software.

A web-based version is planned to support online editing, the import of JSON and database files, and the visualization of asset states associated with threat transmission.

## Research and Use

The database is intended for academic research, threat modeling, defensive security analysis, and risk assessment. Supporting publications and reports remain subject to their respective copyright and licensing terms.

---

Thank you for visiting the SoS Threat Model project!
