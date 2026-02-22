# 🚀 Stress & Load Testing Apache JMeter

Apache JMeter is an essential open-source tool for load testing. It simulates a large group of users accessing and sending requests to a target server at the same time. Using JMeter, we can perform measured performance and load testing (such as measuring response time and throughput). This allows teams to identify bottlenecks, scalability issues, and system weaknesses before the application is launched to production.

This repository contains scenarios and scripts for Stress Testing WMS 2.0 using Apache JMeter. The main goal of Stress Testing is to test and determine the upper limits of system performance, stability, and reliability.

Download Apache JMeter -> [https://jmeter.apache.org/download_jmeter.cgi](https://jmeter.apache.org/download_jmeter.cgi)

## Table of Contents

1. [Background](#1-background)
   - 1.1. [Why is Stress Testing Important?](#11-why-is-stress-testing-important)
   - 1.2. [The Role of Quality Assurance (QA)](#12-the-role-of-quality-assurance-qa)
2. [Concepts and Architecture](#2-concepts-and-architecture)
   - 2.1. [Types of Testing](#21-types-of-testing)
   - 2.2. [QA Team Collaboration](#22-qa-team-collaboration)
3. [What is Stress Testing and Load Testing?](#3-what-is-stress-testing-and-load-testing)
   - 3.1. [Stress Testing Definition](#31-stress-testing-definition)
   - 3.2. [Load Testing Definition](#32-load-testing-definition)
   - 3.3. [Differences Between Load Testing and Stress Testing](#33-differences-between-load-testing-and-stress-testing)
   - 3.4. [Important Metrics in Load Testing](#34-important-metrics-in-load-testing)
4. [Apache JMeter](#4-apache-jmeter)
   - 4.1. [What is Apache JMeter?](#41-what-is-apache-jmeter)
   - 4.2. [Main Features of JMeter](#42-main-features-of-jmeter)
   - 4.3. [Main Components of JMeter](#43-main-components-of-jmeter)
5. [Step-by-Step Tutorial](#5-step-by-step-tutorial)
   - 5.1. [Creating Thread Group](#step-1-creating-thread-group)
   - 5.2. [Configuring Thread Group](#step-2-configuring-thread-group)
   - 5.3. [Adding User Defined Variables](#step-3-adding-user-defined-variables)
   - 5.4. [Configuring User Defined Variables](#step-4-configuring-user-defined-variables)
   - 5.5. [Adding HTTP Request Defaults](#step-5-adding-http-request-defaults)
   - 5.6. [Configuring HTTP Request Defaults](#step-6-configuring-http-request-defaults)
   - 5.7. [Adding HTTP(S) Test Script Recorder](#step-7-adding-https-test-script-recorder)
   - 5.8. [Configuring Test Script Recorder](#step-8-configuring-test-script-recorder)
   - 5.9. [Configuring Recording Controller](#step-9-configuring-recording-controller)
   - 5.10. [Setting Proxy in Browser - Step 1](#step-10-setting-proxy-in-browserstep-1)
   - 5.11. [Setting Proxy in Browser - Step 2](#step-11-setting-proxy-in-browserstep-2)
   - 5.12. [Setting Proxy in Browser - Step 3](#step-12-setting-proxy-in-browserstep-3)
   - 5.13. [Setting Proxy in Browser - Step 4](#step-13-setting-proxy-in-browserstep-4)
   - 5.14. [Setting Proxy in Browser - Step 5](#step-14-setting-proxy-in-browserstep-5)
   - 5.15. [Installing Apache JMeter SSL Certificate - Step 1](#step-15-installing-apache-jmeter-ssl-certificatestep-1)
   - 5.16. [Installing Apache JMeter SSL Certificate - Step 2](#step-16-installing-apache-jmeter-ssl-certificatestep-2)
   - 5.17. [Installing Apache JMeter SSL Certificate - Step 3](#step-17-installing-apache-jmeter-ssl-certificatestep-3)
   - 5.18. [Installing Apache JMeter SSL Certificate - Step 4](#step-18-installing-apache-jmeter-ssl-certificatestep-4)
   - 5.19. [Performing Recording - Step 1](#step-19-performing-recordingstep-1)
   - 5.20. [Performing Recording - Step 2](#step-20-performing-recordingstep-2)
   - 5.21. [Recording Results](#step-21-recording-results)
   - 5.22. [Configuring CSV Data Set - Step 1](#step-22-configuring-csv-data-setstep-1)
   - 5.23. [Configuring CSV Data Set - Step 2](#step-23-configuring-csv-data-setstep-2)
   - 5.24. [Configuring CSV Data Set - Step 3](#step-24-configuring-csv-data-setstep-3)
   - 5.25. [Configuring CSV Data Set - Step 4](#step-25-configuring-csv-data-setstep-4)
   - 5.26. [Adding Listener for Reports - Step 1](#step-26-adding-listener-for-reportsstep-1)
   - 5.27. [Viewing Summary Report](#step-27-viewing-summary-report)
   - 5.28. [Viewing Aggregate Report](#step-28-viewing-aggregate-report)



## 1. Background

### 1.1. Why is Stress Testing Important?

In today's digital era, web and mobile applications face the challenge of serving thousands or even millions of users at the same time. Without proper testing, applications can experience:

- **Downtime** during high traffic
- Slow **response time**
- **Data loss** due to overload
- Poor **user experience**
- **Financial loss** and reputation damage

Stress testing helps identify system limits and find bottlenecks before the application is used by real users.

### 1.2. The Role of Quality Assurance (QA)

QA teams play a vital role in ensuring software quality. Stress testing is an important aspect of non-functional testing that must be done to ensure applications can be reliable under extreme conditions.



## 2. Concepts and Architecture

### 2.1. Types of Testing

In the Quality Assurance world, there are various types of testing with different purposes:

![Types of Testing](design/tipe-testing.jpg)

Based on the diagram above, there are 4 main testing categories:

1. **Unit Testing** 
   - Favorite Tools: Pytest, Mocha (Jest), PHPUnit, Jasmine (Testify)
   - Focus: Testing individual components/smallest units of code

2. **Functional Testing**
   - Favorite Tools: Selenium, Katalon, Cypress
   - Focus: Testing application functionality according to requirements

3. **Stress Testing** ⭐ (Focus of this tutorial)
   - Favorite Tools: Apache JMeter, Locust, LoadRunner
   - Focus: Testing application performance under extreme load

4. **Penetration Testing**
   - Favorite Tools: Burp Suite, Metasploit, OWASP ZAP
   - Focus: Testing application security from attacks

### 2.2. QA Team Collaboration

![QA Team Collaboration](design/colaboration.jpg)

The diagram above shows the collaboration workflow in a QA team for stress testing:

- **Repository Source Code**: Stores all application source code
- **QA Tester 1, 2, 3**: Each tester pulls from the repository and runs test scripts (skema-test-1.jmx, skema-test-2.jmx, skema-test-3.jmx)
- **Target Application Test**: The application being tested receives load from multiple testers at the same time

This collaborative approach allows:
- More realistic load simulation
- Distribution of testing workload
- Testing from various scenarios in parallel



## 3. What is Stress Testing and Load Testing?

### 3.1. Stress Testing Definition

**Stress Testing** is a type of non-functional testing that aims to evaluate system stability and reliability by giving load that exceeds normal operational capacity. The goal is to find the breaking point of the application.

### 3.2. Load Testing Definition

**Load Testing** is a type of performance testing that aims to evaluate system behavior under expected load in normal conditions. Unlike stress testing, load testing focuses on realistic operational conditions.

### 3.3. Differences Between Load Testing and Stress Testing

| Aspect | Load Testing | Stress Testing |
|--|--|-|
| **Purpose** | Test performance under normal load | Find system breaking point |
| **Load** | According to normal/peak expectations | Exceeds maximum capacity |
| **Result** | Performance baseline | Maximum system limits |

### 3.4. Important Metrics in Load Testing

The following table explains the meaning of each statistic column produced by Apache JMeter.

| Column Title | Simple Explanation (What It Means) |
| : | : |
| **# Samples** | Total number of requests successfully sent to the server during testing. |
| **Average** | Average response time for all requests (usually in milliseconds). This shows how fast the server typically responds. |
| **Median** | Response time where 50% of samples are faster and 50% are slower than this value. This helps understand data distribution. |
| **90% Line** | Response time where 90% of samples are faster than this value. This is an important metric for SLA (Service Level Agreement). |
| **Min** | Fastest response time recorded for any request. |
| **Maximum** | Slowest response time recorded for any request. |
| **Error %** | Percentage of requests that failed (produced errors). The ideal value is 0.00%. |
| **Throughput** | Number of requests processed per unit of time (for example, per second, per minute, or per hour). This shows server capacity. |



## 4. Apache JMeter

### 4.1. What is Apache JMeter?

**Apache JMeter** is a Java-based open-source application designed to perform load testing and measure application performance. Originally developed for testing web applications, it has now expanded to test various protocols and technologies.

### 4.2. Main Features of JMeter

🔹 **Multi-Protocol Support**
- HTTP/HTTPS
- FTP
- JDBC (Database)
- SOAP/REST Web Services
- JMS (Java Message Service)
- LDAP
- TCP

### 4.3. Main Components of JMeter

1. **Test Plan**: Main container for all test elements
2. **Thread Group**: Defines the number of users and scenarios
3. **Samplers**: Requests sent to the server (HTTP Request, FTP Request, etc.)
4. **Listeners**: Collect and display test results
5. **Timers**: Control delay between requests
6. **Assertions**: Response validation
7. **Config Elements**: Configuration for samplers (CSV Data, HTTP Defaults, etc.)
8. **Pre/Post Processors**: Actions before/after requests



## 5. Step-by-Step Tutorial

Here is a complete tutorial for performing stress testing using Apache JMeter. Follow each step carefully.

### Step 1: Creating Thread Group

![Creating Thread Group](ss/1-thread-group.png)

**Explanation:**
- Right-click on **Test Plan**
- Select **Add** → **Threads (Users)** → **Thread Group**
- Thread Group is a component that represents virtual users who will make requests to the application

**Thread Group Functions:**
- Set the number of concurrent users
- Set test duration
- Set ramp-up period (time to reach maximum number of users)



### Step 2: Configuring Thread Group

![Configuring Thread Group](ss/2-thread-group.png)

**Explanation:**
In this screenshot, we configure the Thread Group with parameters:

- **Name**: Skema Home (thread group name)
- **Number of Threads (users)**: 100 - Number of virtual users to be simulated
- **Ramp-up period (seconds)**: 10 - Time needed to reach 100 users (10 users/second)
- **Loop Count**: 5 - Each user will repeat the test 5 times

**Thread Properties:**
- ☑️ **Same user on each iteration**: The same user will be used in each iteration
- ☐ **Delay Thread creation until needed**: Threads are created when needed
- ☐ **Specify Thread lifetime**: Determine thread duration

**Action to be taken after a Sampler error:**
- **Continue**: Continue the test even if there are errors



### Step 3: Adding User Defined Variables

![Adding User Defined Variables](ss/3-user-define.png)

**Explanation:**
- Right-click on **Test Plan**
- Select **Add** → **Config Element** → **User Defined Variables**

**User Defined Variables Functions:**
- Store variables that can be used throughout the test plan
- Make maintenance easier (just change in one place)
- Example: base URL, port, path, credentials



### Step 4: Configuring User Defined Variables

![Configuring User Defined Variables](ss/4-user-define.png)

**Explanation:**
This screenshot shows the User Defined Variables configuration with several variables that have been defined. These variables can be used in the test plan with the format `${variable_name}`.

**Common variables defined:**
- `host`: Domain or IP address of the server
- `port`: Port number (80, 443, 8080, etc.)
- `protocol`: http or https
- `base_path`: Application base path

**Benefits:**
- Easy to switch environments (dev, staging, production)
- Reusable across samplers
- Centralized configuration



### Step 5: Adding HTTP Request Defaults

![Adding HTTP Request Defaults](ss/5-http-request-default.png)

**Explanation:**
- Right-click on **Test Plan**
- Select **Add** → **Config Element** → **HTTP Request Defaults**

**HTTP Request Defaults Functions:**
- Define default configuration for all HTTP Requests
- Avoid repetition of configuration in each request
- Parameters defined here will be used by all HTTP Request Samplers



### Step 6: Configuring HTTP Request Defaults

![Configuring HTTP Request Defaults](ss/6-http-request-default.png)

**Explanation:**
HTTP Request Defaults configuration includes:

**Web Server:**
- **Protocol**: http or https
- **Server Name or IP**: Domain or IP address
- **Port Number**: Port used (80 for HTTP, 443 for HTTPS)

**HTTP Request:**
- **Path**: Application base path
- **Method**: GET, POST, PUT, DELETE, etc. (leave blank for default)
- **Content encoding**: UTF-8, etc.

**Advanced:**
- **Retrieve All Embedded Resources**: Get all resources (CSS, JS, images)
- **Use concurrent pool**: Use connection pool for efficiency

With this configuration, all HTTP Requests don't need to define server and protocol anymore.



### Step 7: Adding HTTP(S) Test Script Recorder

![Adding HTTP(S) Test Script Recorder](ss/7-recording.png)

**Explanation:**
- Right-click on **Test Plan**
- Select **Add** → **Non-Test Elements** → **HTTP(S) Test Script Recorder**

**Test Script Recorder Functions:**
- Record browser interactions with the application
- Automatically create HTTP Request samplers
- Very useful for complex web applications
- Capture all requests including AJAX calls

**Alternatives:**
- Manual: Create HTTP Requests one by one
- Import from HAR file
- Convert from Postman collection



### Step 8: Configuring Test Script Recorder

![Configuring Test Script Recorder](ss/8-recording.png)

**Explanation:**
Test Script Recorder configuration includes:

**Global Settings:**
- **Port**: 8888 (proxy port to be used)
- **HTTPS Domains**: Domains to be recorded

**Test Plan Creation:**
- **Target Controller**: Recording Controller (where recording results are saved)
- **Grouping**: How to group requests

**Requests Filtering:**
- **URL Patterns to Include**: URL patterns to be recorded
- **URL Patterns to Exclude**: URL patterns to be ignored (usually static resources)

**HTTP Sampler Settings:**
- **Retrieve All Embedded Resources**: Get all embedded resources
- **Use concurrent pool**: Use connection pool



### Step 9: Configuring Recording Controller

![Configuring Recording Controller](ss/9-recording.png)

**Explanation:**
This screenshot shows various options for adding Recording Controller and other elements.

**Recording Controller** functions as:
- Container to store recording results
- Place where HTTP Request samplers will be added automatically
- Can be placed inside Thread Group

**How to add:**
- Right-click on Thread Group
- Select **Add** → **Logic Controller** → **Recording Controller**



### Step 10: Setting Proxy in Browser - Step 1

![Setting Proxy in Browser - Step 1](ss/10-set-proxy-browser.png)

**Explanation:**
To record browser interactions, we need to configure the browser to use JMeter as a proxy.

**Steps:**
1. Open **Settings/Preferences** in the browser
2. Search for **Network Settings** or **Proxy Settings**
3. Select **Manual proxy configuration**

**Notes:**
- Each browser has a different way to access proxy settings
- Firefox: Settings → Network Settings
- Chrome: Settings → System → Open proxy settings
- Edge: Settings → System → Open proxy settings



### Step 11: Setting Proxy in Browser - Step 2

![Setting Proxy in Browser - Step 2](ss/11-set-proxy-browser.png)

**Explanation:**
The screenshot shows the **Connection Settings** dialog in Firefox.

**Configuration:**
- Select **Manual proxy configuration**
- **HTTP Proxy**: localhost or 127.0.0.1
- **Port**: 8888 (according to the port in JMeter Recorder)
- ☑️ **Also use this proxy for HTTPS**
- **No Proxy for**: localhost, 127.0.0.1 (optional)



### Step 12: Setting Proxy in Browser - Step 3

![Setting Proxy in Browser - Step 3](ss/12-set-proxy-browser.png)

**Explanation:**
Verify that the proxy has been configured correctly.

**Checklist:**
- ✅ HTTP Proxy: 127.0.0.1:8888
- ✅ HTTPS Proxy: 127.0.0.1:8888
- ✅ Proxy active

**Testing:**
- Try accessing a website
- If a certificate error appears, continue to the SSL certificate installation step



### Step 13: Setting Proxy in Browser - Step 4

![Setting Proxy in Browser - Step 4](ss/13-set-proxy-browser.png)

**Explanation:**
The screenshot shows a page explaining proxy configuration in various browsers.

**Tips:**
- Use a separate browser profile for testing
- Or use a browser extension to toggle proxy (FoxyProxy)
- Don't forget to turn off the proxy after recording is complete



### Step 14: Setting Proxy in Browser - Step 5

![Setting Proxy in Browser - Step 5](ss/14-set-proxy-browser.png)

**Explanation:**
Final confirmation that proxy settings are correct and ready for recording.

**Before starting recording, make sure:**
- ✅ JMeter Test Script Recorder is already running (click Start)
- ✅ Browser proxy is already configured to localhost:8888
- ✅ SSL certificate is already installed (for HTTPS)
- ✅ Recording Controller is already added in Thread Group



### Step 15: Installing Apache JMeter SSL Certificate - Step 1

![Installing SSL Certificate - Step 1](ss/15-apache-ssl.png)

**Explanation:**
To record HTTPS traffic, the browser needs to trust the certificate from JMeter.

**Steps:**
1. Open **Settings** → **Privacy & Security** → **Certificates**
2. Click **View Certificates**

**JMeter Certificate Location:**
- JMeter certificate is usually located in the `bin` folder of the JMeter installation
- File name: `ApacheJMeterTemporaryRootCA.crt`
- This certificate is generated automatically when running Test Script Recorder for the first time



### Step 16: Installing Apache JMeter SSL Certificate - Step 2

![Installing SSL Certificate - Step 2](ss/16-apache-ssl.png)

**Explanation:**
The screenshot shows the **Certificate Manager** in the browser.

**Steps:**
1. Select the **Authorities** tab (Certificate Authorities)
2. Click **Import**
3. Browse to the location of the `ApacheJMeterTemporaryRootCA.crt` file

**Notes:**
- This certificate is temporary and only for testing
- Don't use this certificate in production
- The certificate will be different every time JMeter is reinstalled



### Step 17: Installing Apache JMeter SSL Certificate - Step 3

![Installing SSL Certificate - Step 3](ss/17-apache-ssl.png)

**Explanation:**
After importing the certificate, the browser will display a confirmation dialog.

**Trust Options:**
- ☑️ **Trust this CA to identify websites**
- ☑️ **Trust this CA to identify email users** (optional)
- ☑️ **Trust this CA to identify software makers** (optional)

Click **OK** to save.



### Step 18: Installing Apache JMeter SSL Certificate - Step 4

![Installing SSL Certificate - Step 4](ss/18-apache-ssl.png)

**Explanation:**
Verify that the Apache JMeter certificate is installed correctly.

**How to verify:**
1. Open Certificate Manager
2. Search for "Apache" or "JMeter" in the authorities list
3. Make sure the certificate is active

**Troubleshooting:**
- If there is still an SSL warning, restart the browser
- Make sure the certificate is imported to the correct tab (Authorities)
- Check the certificate expiration date



### Step 19: Performing Recording - Step 1

![Performing Recording - Step 1](ss/19-on-recording.jpg)

**Explanation:**
After all configuration is complete, it's time to start recording!

**Steps:**
1. In JMeter, click the **Start** button on HTTP(S) Test Script Recorder
2. JMeter will start listening on port 8888
3. Status will change to "Recording..."

**Recording active indicators:**
- Status bar shows "Recording in progress"
- Start button changes to Stop
- Port 8888 is active and listening



### Step 20: Performing Recording - Step 2

![Performing Recording - Step 2](ss/20-on-recording.jpg)

**Explanation:**
Interact with the web application you want to test.

**Recording Tips:**
- Do a realistic flow (login → browse → action → logout)
- Don't go too fast, give natural pauses
- Avoid opening new tabs or windows
- Focus on one user journey
- Record the steps taken for documentation

**What will be recorded:**
- All HTTP/HTTPS requests
- Headers
- Parameters
- Cookies
- Form data

**What will not be recorded:**
- WebSocket (needs plugin)
- Client-side JavaScript execution
- Local storage operations



### Step 21: Recording Results

![Recording Results](ss/21-on-recording.png)

**Explanation:**
After recording is complete, click **Stop** in Test Script Recorder.

**Recording results:**
- All HTTP requests will appear in Recording Controller
- Each request becomes an HTTP Request Sampler
- Headers and parameters are automatically captured
- Tree structure shows request hierarchy

**Next steps:**
1. Review all recorded requests
2. Delete unnecessary requests (static resources, analytics, etc.)
3. Add assertions for validation
4. Add extractors for dynamic values
5. Parameterize with CSV data



### Step 22: Configuring CSV Data Set - Step 1

![Configuring CSV Data Set - Step 1](ss/22-csv-login.png)

**Explanation:**
To perform testing with multiple users, we need to use data from a CSV file.

**Steps:**
- Right-click on **Thread Group**
- Select **Add** → **Config Element** → **CSV Data Set Config**

**CSV Data Set Config Functions:**
- Read data from CSV file
- Each thread will use a different row
- Supports multiple variables
- Can be looped or stopped when data runs out



### Step 23: Configuring CSV Data Set - Step 2

![Configuring CSV Data Set - Step 2](ss/22-csv-login-2.png)

**Explanation:**
The screenshot shows a CSV file containing login data.

**CSV Format:**
```csv
username,password
user1,pass1
user2,pass2
user3,pass3
```

**Best Practices:**
- First row is the header (variable names)
- Use consistent delimiter (comma, semicolon, tab)
- Encode file in UTF-8
- Save file in an easily accessible location

**File location:**
- Can use absolute path: `D:\data\users.csv`
- Or relative path: `data-login.csv` (relative to .jmx file)



### Step 24: Configuring CSV Data Set - Step 3

![Configuring CSV Data Set - Step 3](ss/23-csv-login.png)

**Explanation:**
Detailed CSV Data Set Config configuration.

**Important parameters:**
- **Filename**: Path to CSV file
- **File encoding**: UTF-8 (recommended)
- **Variable Names**: username,password (according to CSV header)
- **Delimiter**: , (comma)
- **Recycle on EOF**: True (repeat from the beginning if data runs out)
- **Stop thread on EOF**: False (don't stop thread)
- **Sharing mode**: All threads (all threads share the same data)

**Sharing Mode Options:**
- **All threads**: All threads in all thread groups share data
- **Current thread group**: Only threads in this group share
- **Current thread**: Each thread has its own data
- **Edit**: Custom identifier



### Step 25: Configuring CSV Data Set - Step 4

![Configuring CSV Data Set - Step 4](ss/24-csv-login.png)

**Explanation:**
After CSV Data Set Config is configured, variables can be used in HTTP Request.

**How to use variables:**
- Format: `${variable_name}`
- Example: `${username}`, `${password}`

**Usage in HTTP Request:**
- Body data: `{"username":"${username}","password":"${password}"}`
- Parameters: name=username, value=${username}
- Headers: Authorization=Bearer ${token}

**Validation:**
- Use Debug Sampler to see variable values
- Or View Results Tree to see actual request



### Step 26: Adding Listener for Reports - Step 1

![Adding Listener - Step 1](ss/25-report.png)

**Explanation:**
Listeners are used to view and analyze test results.

**Steps:**
- Right-click on **Thread Group**
- Select **Add** → **Listener**

**Types of Listeners:**
- **View Results Tree**: View details of each request/response
- **Summary Report**: Statistical summary
- **Aggregate Report**: Aggregate statistics with percentile
- **Graph Results**: Performance graph
- **Response Time Graph**: Response time graph
- **Backend Listener**: Send results to external system (InfluxDB, Graphite)

**Recommendations:**
- Use View Results Tree for debugging
- Use Summary/Aggregate Report for analysis
- Don't use too many listeners during load testing (consumes resources)



### Step 27: Viewing Aggregate Report

![Viewing Aggregate Report](ss/26-report.png)

**Explanation:**
Aggregate Report is similar to Summary Report, but with additional percentile information.

**Important columns:**
- **Label**: Sampler/request name
- **# Samples**: Number of requests sent
- **Average**: Average response time (ms)
- **Min**: Minimum response time
- **Max**: Maximum response time
- **Std. Dev.**: Standard deviation
- **Error %**: Error percentage
- **Throughput**: Requests per second
- **Received KB/sec**: Bandwidth received
- **Sent KB/sec**: Bandwidth sent
- **Avg. Bytes**: Average response size


**Additional columns:**
- **Median**: Middle value (50th percentile)
- **90% Line**: 90% of requests complete within this time
- **95% Line**: 95% of requests complete within this time
- **99% Line**: 99% of requests complete within this time

**Example interpretation:**
- Median = 200ms, 90% = 500ms, 99% = 2000ms
- Meaning: 50% of requests complete in 200ms, 90% in 500ms, but 1% need up to 2 seconds

**Best Practice:**
- Focus on percentile, not just average
- Average can be misleading due to outliers
- Set SLA based on 90th or 95th percentile


### Step 27: Viewing Result Tree

![Viewing Result Tree](ss/27-report.png)

**Explanation:**
View Results Tree displays detailed information about each request/response.
