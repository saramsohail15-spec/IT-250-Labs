# Lab 01: Enterprise Infrastructure Audit
**Date:** March 2026  
**Status:** In progress 

## 🎯 Objective
The objective of this lab was to analyze a real-world enterprise infrastructure failure and understand how configuration errors can impact system availability and reliability in large-scale environments.

## 🛠️ Tools Used
* Wireshark (Traffic Analysis)
* Github

## 🔍 Key Findings
1. A routine BGP configuration change unintentionally withdrew Facebook’s routes from the global internet, making its services unreachable.
2. The outage affected both external services and internal systems, including employee access tools and badge readers.
3. The absence of effective out-of-band management significantly delayed incident response and recovery efforts.

## 💡 Lessons Learned
This lab demonstrated the risks associated with single points of failure in enterprise network design. In real-world environments, organizations should implement redundancy, staged configuration changes, and out-of-band access mechanisms to ensure continued operability during critical network failures.

## 📸 Proof of Work
![Network Diagram Placeholder](link-to-your-image-here.png)
