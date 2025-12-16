# HuskyLog

<img width="1280" height="450" alt="uconn_wifi_measuring" src="https://github.com/user-attachments/assets/1c4153fd-3242-408d-bfc4-a6a7ba2a1ce1" />

## What is HuskyLog?
On a large campus like UConn Storrs, it is hard to keep track of the entire campus's network status all at once. HuskyLog is an app that logs Wi-Fi metrics for maintenance to quickly act upon. HuskyLog leverages the AWARE framework, which enables the use of mobile device sensors in order to record data.

### History of HuskyLog
UConn needed a way to locate poor internet connection on campus, without infringing on the privacy of their users. In order to meet this demand, HuskyLog was brought to life in 2026 by a group of students at UConn studying computer science working under advisor Bing Wang.

These students are:
* Tam Nguyen (Manager)
* Nick Garcia
* Brionna Hall
* Alex Moses
* Adam Putra

## What is HuskyLog For?
HuskyLog does the following:
- Collect real-time Wi-Fi metrics via mobile device sensors.
- Perturb location-related data before reaching server-side.
- Map metrics to perturbed locations.
- Report to live maintenance crew for recovery.

## What Problem Does HuskyLog Solve?
Logging network-data raises privacy concerns since it requires constant location logging. In order to protect user privacy, we make sure to perturb any location information before reaching the server. This way, there is no info for a bad actor to take advantage of.



