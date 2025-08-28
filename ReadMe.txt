# Find_Inventory API Testing with JMeter

## Overview

This JMeter test script is designed to validate the **Find_Inventory API** for multiple line items. It simulates multiple users requesting inventory availability and helps measure system performance, especially under load conditions.

---

## Script Features

1. **Purpose**  
   The JMX script is used to test the **Find_Inventory** API with multiple line items per request.

2. **Dynamic Item Selection**  
   - Utilizes **CSV Data Set Config** to read item IDs dynamically.
   - Sends different items for a single user during execution, simulating real-world variety.

3. **Inventory Response**  
   - The `Find_Inventory` API returns product availability including:
     - **ShipNode**
     - **Expected Delivery Date**

4. **Transaction Control (TPH)**  
   - To achieve the target **Transactions Per Hour (TPH)**, the script incorporates:
     - **Throughput Controller**
     - **Flow Control Action**

---

## Execution Instructions

### GUI Mode

Use GUI mode when the **user count is 100 or fewer**.

### Non-GUI Mode (Recommended for Load Testing)

For larger user loads, run the test in **Non-GUI Mode** using the command line:

```Parameters:
jmeter -Djavax.net.ssl.keyStore="Environment certificate " -Djavax.net.ssl.keyStorePassword=password -Djavax.net.ssl.keyStoreType=PKCS12 -n -t "Script  
    Path" -l Result Path -e -o HTML Report(If Requried). 
-n : Run in Non-GUI mode

-t : Path to the JMX test script

-l : Path to store result logs (JTL)

-e : Generate HTML Report

-o : Output directory for HTML report

-r : Use when running tests from slave machines```
