# Introduction



## Purpose

Our project aims to provide an IoT based smoke map for Sejong University Campus.



## Motivation

Complaints about smokers who smoke outside of smoking zones have been ever existing within the campus. Many efforts were made to solve this problem, but they were unsuccessful. To tackle this problem, we decided to suggest a new solution.



## Goals

To develop a successful smoke map service, we set the following goals:

* Detect smoke in non-smoking areas. 
* If smoke is detected, alert the smoker via buzzer.  
* Show the density of smoke on campus map.  
* Provide access to the map through a mobile application. 




## Challenges

There were several challenges during this project:

* oneM2M had to be studied from scratch:

  None of the team members had experience with oneM2M

* Late arrival of devices:

  We could not start a lot of tasks until we received the required devices.

* No one had experience with sensor and actuators

* Mobius server setting was difficult due to a lot of dependencies

* One our members left the team when we were 1 month into the project:

  So, we were a team of 3 members when others had 4-6 members.



# Project Management



## Schedule Management

Work Distribution

| Areum Lee     | Project managem ent, SW  design, Embedded device connections, Documentation |
| ------------- | ---------------------------------------- |
| Seongwon Hyun | Server development,  Client development  |
| Seok Yoon     | Smartphone application development       |

WBS

![image](https://user-images.githubusercontent.com/14085555/33664857-65c272aa-dad8-11e7-9796-28b45e286ae2.png)
<img src="https://user-images.githubusercontent.com/14085555/33664857-65c272aa-dad8-11e7-9796-28b45e286ae2.png">

## Collaboration Tools

The following collaboration tools wereused:

* Github – for development
* Slack – for sharing projectdocuments, code, and references.



# Design specifications



## Use Case

This clause briefly describes the use casefrom perspective of service being provided by the oneM2M platform. The physicaldevice components are introduced in the current clause.

The described use case enables smokemonitoring through an android mobile application, which has access to a oneM2Mservice platform.

An overview of the use case is shown inFig.1. The main components are as follows:

* Smoke detecting sensor
* Alarm actuator
* Raspberry Pi
* Mobius server
* Smartphone application

Each smoke detecting sensor and actuatorare attached to a Raspberry Pi board, and are deployed in any place as needed.Each Raspberry Pi, in turn, is connected with Mobius server.

The smartphone hosts an application toretrieve and display data from the sensors.
![image](https://user-images.githubusercontent.com/14085555/33664990-c3cd1008-dad8-11e7-9052-b2a38a54df8b.png)


## Architecture

This clause describes the architecture ofthe implemented use case with components represented by the oneM2M entityroles. In this use case:

* IN-CSE (Infrastructure Node –Common Services Entity) is hosted in the Mobius server.
* All Raspberry Pi are grouped ascontainers under a single ADN-AE (Application Dedicated Node – ApplicationEntity) named ADN-AE-SAYS.
* Sensors and actuators are subcontainers under each Raspberry Pi container.
* The smartphone hosts an ADN-AE(Application Dedicated Node – Application Entity).

The architecture is shown in Fig.2.
![image](https://user-images.githubusercontent.com/14085555/33664992-c694ce02-dad8-11e7-86f0-b9703edbff67.png)


## Resource Structure

The final resource structure is as shown in figure 3. We presumed that our service will not run on an independent server just for our service, but on a common platform for various other IoT services. For this reason, we created a separate AE node named ADN-AE-SAYS. This would make management and addition of IoT services easier on the Mobius server.
![image](https://user-images.githubusercontent.com/14085555/33664994-c931282c-dad8-11e7-8081-69cc888dad46.png)


# Procedures



## Introduction

Through our service, the user can use thesmartphone application to monitor the sensor data. To realize these functions,the deployment of the oneM2M standard in the present use case requiresprocedures that are classified as follows: 

* **Registration:** registration of AE.
* **Initial Resource Creation:** containsresource creation.
* **Sensor data POST:** post sensor data tothe Mobius server.
* **Discovery and retrieval:** discovery andretrieval of sensor data through a smartphone application.



## Call Flows



### Registration

The first step is registration of RaspberryPi and smartphone application. First, Raspberry Pi will register with oneM2Mservice platform. The smartphone applications can register with the oneM2M serviceplatform anytime as needed.

Call flows regarding the registration phasedepicted in figure 4 are ordered as follows:

1. Raspberry Pi (Container) registers into oneM2M serviceplatform(IN-CSE)
2. Smartphone application (ADN-AE) registers into oneM2M serviceplatform(IN-CSE)
  ![image](https://user-images.githubusercontent.com/14085555/33664999-ccd8b4a4-dad8-11e7-942b-5023cb13ff49.png)


### Initial Resource Creation

After registration, it is necessary tocreate container resource for each Raspberry Pi device. Call flows regardingthe initial resource creation phase depicted in figure 5 are ordered as follows:

1. A container resource is created in the oneM2M serviceplatform(IN-CSE) for each Raspberry Pi device under ADN-AE-SAYS.
2. Two sub container resources(sensor and actuator) are created undereach Raspberry Pi container in the oneM2M service platform(IN-CSE).

![image](https://user-images.githubusercontent.com/14085555/33665004-d0b2f008-dad8-11e7-91b6-8acd74db1ad2.png)


### Sensor data post

The sensor has to send ppm data to the server, so that it can be accessed by the smartphone application. So, the Raspberry Pi container sends sensor data to oneM2M service platform(IN-CSE).
![image](https://user-images.githubusercontent.com/14085555/33665013-d4bfd6e8-dad8-11e7-85a6-625757048793.png)

### Discovery and retrieval

The smartphone application needs ppm data so that it can show the changes in smoke concentration. For this, the application retrieves data every 5 seconds from the server. Call flows regarding the discovery and retrieval depicted in figure 7 are ordered as follows:

1.	The smartphone application(ADN-AE) sends a request to oneM2M service platform(IN-CSE).
2.	oneM2M service platform(IN-CSE) sends the ppm as a response to the Smartphone App(ADN-AE).

![image](https://user-images.githubusercontent.com/14085555/33725496-a360d9fc-dbb5-11e7-8451-d4eb18a592b5.png)


# Implementation



## Development Environment

| Mobius  server OS                        | Ubuntu  17.04 |
| ---------------------------------------- | ------------- |
| Node  device OS                          | Raspbian      |
| Smartphone  application development tool | Unity         |
| Server/Node  programming                 | Pycharm,  vim |
| Source  code management                  | Git,  Github  |

## Mobius Server



### Server Installation

We installed 'Ubuntu 17.04' OS and dependencies(Node JS, Mysql, Mosquitto) on our server which has public IP address to use Mobius platform. And we pulled Mobius project from IoTKETI's Github repository (https://github.com/IoTKETI/Mobius) and configured the settings for the server as explained in the #Configuration column (https://github.com/IoTKETI/Mobius#configuration).

### Mobius platform testing and initial registration

To check proper functioning of the Mobius server, Postman was used to test APIs of the server. Postman is a Chrome browser extension which can test APIs of servers. We downloaded Mobius_API_Release2.postman_collection.json file from IoTKETI's Github repository (https://github.com/IoTKETI/oneM2M-API-Testing) to test out Mobius platform.
After verifying the proper functioning of the Mobius server, we built a resource structure for our service by registration of entities using Postman.



Example (AE resource creation) :

```xml
<?xml version="1.0" encoding="UTF-8"?>
<m2m:ae mlns:m2m="http://www.onem2m.org/xml/protocols" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" rn="SaysNode">
<api>0.2.481.2.0001.001.000111</api>
<lbl>key1 key2</lbl>
<rr>true</rr>
</m2m:ae>

```





## Node Device Setup



### Components

To make a 'Smoke Detector', we decided touse the following components.

* Raspberry Pi 3 (Model B+)
* MQ-2 (Methane, Butane, LPG,smoke) sensor
* MH-FMD Buzzer
* MCP3002 Analog to DigitalConverter



### Raspberry Pi setup

We installed Raspbian OS on our Raspberry Pi3. Raspbian is one of many Linux operation systems, and is based on Ubuntu OS. So, we can use Python, Node JS, Apt-get. We used Python to interact with the Sensor and the Buzzer. We downloaded Raspbian Image from raspberrypi.org (https://www.raspberrypi.org/downloads/raspbian/) and copied image to SD card.

Copying an image to sd card:

​						`sudo dd bs=1m if=./raspbian-jessie.img of=/dev/rdisk3`

Then, we insert SD card to Raspberry Pi 3 and power up.

### Wire connections

Raspberry Pi GPIO Pin information, MQ-2 Sensor datasheet, MCP3002 datasheet, and MH-FMD Buzzer datasheet were referenced for success connection of all devices.

First, before connecting the devices, connect a breadboard to the VSS and GND pin of Raspberry Pi. VSS and VDD/GND for all devices will be connected to the breadboard.

##### MCP3002 connection

* Pin 7 of MCP3002, which is theCLK pin is connected to GPIO 11 which is the CLK pin of Raspberry Pi.
* Connect MOSI pin of RaspberryPi to DIN of MCP3002, and MISO pin of Raspberry Pi to DOUT of MCP3002.

Refer to the following schematic diagram:

![image](https://user-images.githubusercontent.com/14085555/33725494-9ebc6ff6-dbb5-11e7-8f9c-3f0b60cf87d7.png)

##### Sensor connection

* Connect the VCC and GND pins tothe breadboard.
* The I/O signal pin is connectedto pin 2 of the MCP3002. This is converted into digital signal and sent to RaspberryPi by connecting pin 1 of MCP3002 to GPIO 8 of Raspberry Pi.

##### Buzzer connection

* Connect the VCC and GND pins tothe breadboard.
* The I/O signal pin is connectedto GPIO 19 of Raspberry Pi.

![image](https://user-images.githubusercontent.com/14085555/33665096-1ba39dd8-dad9-11e7-8cb1-7ba71fd6f5e1.png)

## Node Device Programming

Sources can be found here: https://github.com/reum/IoT_SAYS/tree/master/RaspberryPi

### Preparation

Before connecting the Sensor and Buzzer, the GPIO feature on Raspbian OS should be enabled. To enable it, Press the Raspberry Pi icon on top bar. And press the Preference and Raspberry Pi Configuration. Then Press the 'Interface' on new Windows, Check the 'enable check box' of SPI label. And we should install the requests library for Python. Requests is a library for interaction with server in HTTP(S). Command for installation : sudo pip install requests

### Sensor programming

To receive the data from sensor(MQ-2) and analog converter(MCP3002), we used an example code from internet.

https://github.com/hackabletype/37-SensorsCode/blob/master/raspberrypi/ldr/botbook_mcp3002.py

This is an example code for receiving the data from sensor and analog converter by using botbook_mcp3002 module.

```python
import botbook_mcp3002 as mcp #
def getSmokeLevel():
  smokeLevel= mcp.readAnalog()
return smokeLevel
```



### Buzzer programming

We enable the buzzer to detect the smoke or gas while Raspberry Pi is running. We found an example code for active buzzer here: https://www.sunfounder.com/learn/sensor-kit-v2-0-for-raspberry-pi-b-plus/lesson-10-buzzer-module-sensor-kit-v2-0-for-b-plus.html

We wrote our buzzer enabling code by referring to the above example code. When we run the script, we enter the amount of time for the buzzer to stay active, and the buzzer will be enabled for that much of time.

```python
#!/usr/bin/env python
import RPi.GPIO as GPIO
import time
import sys

BuzzerPin = 19 # Raspberry Pi Pin 17-GPIO 17

def setup():
    GPIO.setmode(GPIO.BCM) # Set GPIO Pin As Numbering
    GPIO.setup(BuzzerPin, GPIO.OUT)
#GPIO.output(BuzzerPin, GPIO.HIGH)

def on():
    GPIO.output(BuzzerPin, GPIO.LOW)
#GPIO.output(BuzzerPin, True)

def off():
    GPIO.output(BuzzerPin, GPIO.HIGH)
#GPIO.output(BuzzerPin, False)

def beep(Delay):
    time.sleep(Delay)
    GPIO.cleanup() # Release resource
    time.sleep(Delay)

if __name__ == '__main__': # Program start from here
    if len(sys.argv) != 2:
        exit()
        
        delay = sys.argv[1]
        delay = float(delay)
        
        setup()
    try:
        beep(delay);
except KeyboardInterrupt: # When 'Ctrl+C' is pressed, the child program destroy() will be executed.
    destroy()

```





### Client programming

We should follow the oneM2M standard to send the data of sensor to the server. So, we referred the Postman and Mobius-API-Configuration.json to get header and body structure. Finally, we got the information to generate 'contentinstance' in container on platform.

#### Header

```http
X-M2M-RI: 12345
X-M2M-Origin: /0.2.481.1.21160310105204806
Content-Type: application/vnd.onem2m-res+xml; ty=4
Cache-Control: no-cache
```

#### Body

```Xml
<?xml version="1.0" encoding="UTF-8"?>
<m2m:cin xmlns:m2m="http://www.onem2m.org/xml/protocols" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
<con> 0 ppm</con>
</m2m:cin>
```

A new ContentsInstace can be created by utilizing the above information and sending a POST method to the url of a sensor (ex. http://says.zeroday.me:7579/Mobius/SaysNode/Zone1/Sensor )



### Smoke Detector programming

By combining the results of 5.3.1, 5.3.2, 5.3.3, and 5.3.4, we completed the development of out smoke detector.

* botbook_mcp3002.py : Provides function for interactacting with sensor.
* buzzer.py : Activate buzzer for N seconds
* buzzer_off.py : Deactivate buzzer
* smoke_detector.py : Smoke detector
* smoke_detector_tester.py : Send dummy ppm data to server
  * Raspberry Pi checks for smoke every 2 seconds 
  * If the smoke detection level exceeds 150 ppm, the buzzer is enabled for 1 second. (The interval and condition for alarm can be modified!)

```Python
import time
import botbook_mcp3002 as mcp #
import os
import requests

INTERVAL = 2
TARGET_CT = "Zone1"

def header_parser(header_str):
    # Convert HEAD_str to dict.
    headers = {}
    header_str_lst = header_str.split("\n")
    for head in header_str_lst:
        if ":" in head:
            tmp = head.split(": ")
            key = tmp[0]
            value = "".join(tmp[1:])
            headers[key] = value
    return headers

# Send sensor's data to Mobius server
def send_data(target_ct ,ppm):
    header_str = """X-M2M-RI: 12345
        X-M2M-Origin: /0.2.481.1.21160310105204806
        Content-Type: application/vnd.onem2m-res+xml; ty=4
        Cache-Control: no-cache"""
    
    # Building payload to send server.
    POST = """<?xml version="1.0" encoding="UTF-8"?>
        <m2m:cin xmlns:m2m="http://www.onem2m.org/xml/protocols" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
        <con>"""+str(ppm)+""" ppm</con>
            </m2m:cin>"""
        
        # Parse header to interact with Mobius server
        headers = header_parser(header_str)
        try:
        # Send seonsor's data to Mobius server
        req = requests.post("http://says.zeroday.me:7579/Mobius/SaysNode/Zone1/Sensor", POST, headers=headers)
        if req.status_code == "200":
            # If success,
            return True
        else:
        return False
        except:
            print("[-] An error occured. Check your internet connection..")

def getSmokeLevel():
    smokeLevel= mcp.readAnalog()
    return smokeLevel

def main():
    while True:
        time.sleep(INTERVAL)
        smokeLevel = getSmokeLevel()
        print("[ ] Current smoke level is %i " % smokeLevel)
    send_data(TARGET_CT, smokeLevel)
        if smokeLevel > 150:
            print("[!] Smoke detected")
            # Active buzzer for n seconds.
            os.system("python /home/pi/Desktop/buzzer.py 1")

main()

```



### Smoke Detector setting

To initialize the sensor and execute the script automatically, we modified the boot script on Raspbian OS.

```sh
#!/bin/sh -e
#
# rc.local
#
# This script is executed at the end of each multiuser runlevel.
# Make sure that the script will "exit 0" on success or any other
# value on error.
#
# In order to enable or disable this script just change the execution
# bits.
#
# By default this script does nothing.

# Print the IP address
_IP=$(hostname -I) || true
if [ "$_IP" ]; then
    printf "My IP address is %s\n" "$_IP"
fi

service ssh restart
screen -dm python /home/pi/Desktop/buzzer_off.py &
sleep 1
screen -dm python /home/pi/Desktop/smoke_detector.py &
exit 0

```

This script has three commands. 

1. Run SSH server
2. Deactivate the Buzzer
    * When we power up the RaspberryPi, the buzzer sounds an alarm. So, we made a script for disabling it when the Raspberry Pi is booted.
3. Execute Smoke Detector

If we configure these three scripts to runright after booting, we can manage the Raspberry Pi anywhere and anytime. Also,the script will automatically run even after reboot.



## oneM2M browser

KETI distributes a program for monitoring the resource tree of a Mobius server in real time. To use this program, we should download the oneM2MBrowser project from IoTKETI's repository. https://github.com/IoTKETI/oneM2MBrowser

* Download the zip file: https://github.com/IoTKETI/oneM2MBrowser/blob/master/Installer/Installer_v1.0.4.19.zip 
* Unzip and execute the installer
* Done!

We used the oneM2M Browser to easily check each entity in the resource structure. Run oneM2M Browser and enter the url of the entity you want to see. In our case, we can see the following screen on accessing this address: http://says.zeroday.me:7579/Mobius/SaysNode

![image](https://user-images.githubusercontent.com/14085555/33665108-22b8d908-dad9-11e7-8a63-63946ae9388c.png)

## Smartphone Application



### UI design

##### Title Scene

The title scene appears when the app is run

![image](https://user-images.githubusercontent.com/14085555/33665112-24a158f8-dad9-11e7-8110-5f8cf4b9221a.png)

##### Compus map

![image](https://user-images.githubusercontent.com/14085555/33698983-8deefe62-db53-11e7-8616-37d133a44402.png)

The campus map is divided into 14 sections. We activated six sections – Gwanggaeto Building, Chapel, Yulgok-gwan, Yongduk-gwan, Student Union Building, and Library. Remaining sections can be activated later on.

The application gets ppm data from the server every 5 seconds, and immediately responds by displaying color on the campus map. The data manager stores the ppm data from the server, and processes the sensor data.

##### Viewing data for individual sections

By touching the menu icon, we can see the list of activated sections. Touching each button will move to each Section Scene

![image](https://user-images.githubusercontent.com/14085555/33698984-9027369a-db53-11e7-8101-0171e8f86029.png)

![image](https://user-images.githubusercontent.com/14085555/33698986-93018e06-db53-11e7-9a1c-328431e11dad.png)

### Programming

##### Data request from Mobius server

WWWForm Request was used to get data from the server. Update() function requests for data from the Mobius server every 5 seconds, and receives it in JSON format. Then, the ppm data is parsed and stored. This stored data is constantly updated within the application.

```csharp
    // GET Request 
    public WWW GetData(string url)
    {
        Dictionary<string, string> headers = new Dictionary<string, string>();
        headers.Add("Accept", "application/json");
        headers.Add("X-M2M-RI", "12345");
        headers.Add("X-M2M-Origin", "0.2.481.1.21160310105204806");
        headers.Add("Content-Type", "application/vnd.onem2m-res+json; ty=4");
        headers.Add("Cache-Control", "no-cache");
        Debug.Log("URL : " + Url);
        WWW www = new WWW(url, null, headers);
        StartCoroutine("dataEnumerator", www);
        return www;

    }
    IEnumerator dataEnumerator(WWW www)
    {
        yield return www;

        if (www.error == null)
        {
            Debug.Log("Data Submitted");
            Debug.Log("www Result: " + www.text);
            ProcessPlayer(www.text);
        }
        else
        {
            Debug.Log(www.error);
        }
    }
```



##### ppm concentration display

Depending on the value of ppm, the color is set to red, yellow, or green. The color will be red if the value exceeds 150, yellow if it is in the range of 70 and 150, and green if is equal or below 70.

```csharp
    void CheckPPM()
    {
        if (ras_1_ppm >= 150)
        {
            render.color = new Color32(220, 10, 10, 150);
        }
        else if (ras_1_ppm < 150 && ras_1_ppm >= 70)
        {
            render.color = new Color32(200, 220, 10, 150);
        }
        else
        {
            render.color = new Color32(90, 220, 40, 150);
        }
    }

```



# Final Test

The smoke map service functioned successfully, as described as follows:

* The resource tree along with the changes in content instance values were constantly being updated, which could be checked through oneM2M browser.
* The smartphone application retrieved data from the Mobius server and showed the changes in ppm concentration by changing color on the campus map.
* When the ppm value exceeded 150, the buzzer connected to the Raspberry Pi sound an alarm to alert the smoker.

Our demo can be seen here: 

* [OneM2M browser simulation](https://youtu.be/VNwNnEyy9j8)
* [Smartphone application demo](https://youtu.be/boSJJ2guOQg)
* [Smoke detector demo](https://youtu.be/K52YeXZetFs)
* [Full simulation demo](https://youtu.be/rhAgO2TkC5c)

![image](https://user-images.githubusercontent.com/14085555/33725765-791e2cfc-dbb6-11e7-8a9e-6fdd1cd2ad88.png)

# Future Work

Ideas for further improvement are as follows:

* Make more Raspberry Pi nodes around the campus to get a more accurate smoke map.
* Implement function to provide the most smoke-free route in the campus.
* Implement function to export collected data as csv, excel, etc so that it can be used for various purposes such as non-smoking campaigns.









## Team members

| ![image](https://user-images.githubusercontent.com/14085555/33664937-9f1d2a04-dad8-11e7-9d19-7d7d66c5b3ec.png) | **[Areum Lee](https://github.com/reum)**, Department of Computer and Information Security @ Sejong University |
| ---------------------------------------- | ---------------------------------------- |
| ![image](https://user-images.githubusercontent.com/14085555/33664948-a2f16424-dad8-11e7-81d4-623d65b732de.png) | **[Seongwon Hyun](https://github.com/sweetchipsw)**,  Department of Computer and Information Security @ Sejong University |
| ![image](https://user-images.githubusercontent.com/14085555/33664975-b4c6a362-dad8-11e7-971f-30cf1542ba2f.png) | **[Seok Yoon](https://github.com/rifjvn07)**,  Department of Physics @ Sejong University |










