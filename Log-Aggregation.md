## Overview
- [**Log aggregation basics**]()
- [**Send log to Splunk (Local)**]()
   - [Step 1: Set up a data input point]()
   - [Step 2: Set Spring application for sending the log to Splunk]()
- [**Send log to Papertrail (Cloud)**]()

## Log aggregation basics
There are 2 main log aggregation solutions:
- **Local**: Send log to the local log server.
- **Cloud**: Send log to the cloud log server.

## Send log to Splunk (Local)
### Step 1: Set up a data input point
#### Step 1.1: Login the Splunk web portal

#### Step 1.2: Click "Add Data" under "Explore Splunk Enterprise" dashboard

#### Step 1.3: Choose "Monitor" under "Or get data in with the following methods" section

#### Step 1.4: Select Source
- On the left side, select "TCP / UDP".
- For choosing TCP or UDP, if you want to send the log by syslog traffic, use "UDP". You can also send the log by TCP traffic for better transmission reliability.
- Set the port number.

#### Step 1.5: Input Settings
- **Source type**
   - Choose "Select".
   - Select Source Type: Choosing "Application" -> "catalina".
- **App context**
   - By default, you can choose "Search and Reporting (search)".
   - If you have created your own app, you can select the app you created.
- **Host**
   - Splunk can track the log sender by DNS (hostname) or IP (address).
- **Index**
   - Choose "Default"

#### Step 1.6: Review

#### Step 1.7: Done

### Step 2: Let Spring application send the log to Splunk

## Send log to Papertrail