

# Smart Heater Lamp API Integration Guide

Welcome to the Smart Heater Lamp API Integration Guide! In this manual, we'll walk you through the process of integrating an API into your Arduino to enhance the functionality of your smart heater lamp. This guide will provide a step-by-step explanation of how to connect your lamp to external services and expand its capabilities.
![manual_IoT](https://github.com/Alexiatech/Manual-IoT/assets/118124953/90f85455-0f5c-4ab4-a016-a0eb60b6f935)



## Table of Contents

1. [Introduction](#introduction)
2. [Materials Needed for API Integration](#Materials Needed for API Integration)
3. [Step 1: Setting Up Your Development Environment](#step-1-setting-up-your-development-environment)
4. [Step 2: Understanding the API](#step-2-understanding-the-api)
5. [Step 3: Arduino Code Implementation](#step-3-arduino-code-implementation)
6. [Step 4: Testing and Troubleshooting](#step-4-testing-and-troubleshooting)
7. [Conclusion](#conclusion)

## Introduction

In this document, I will guide you through the process of obtaining the necessary API and attempting to integrate it into the Arduino. The goal is to replicate how the system will function within a real heating lamp system. To achieve this, I will simulate the setup using lamps and sensors, and I'll search for a suitable API online to emulate the system.

Throughout this documentation, I will not only detail the steps I've taken but also share any error messages I encounter and any challenges I face during this process.
![web-api-la-gi](https://github.com/Alexiatech/Manual-IoT/assets/118124953/85352148-bc1e-424a-9e5b-3b247bfc3d64)


## Materials Needed for API Integration

To successfully integrate an API into your Arduino for the smart heater lamp project, you will need the following components:

- **Arduino Board:** This is the core component of your project, responsible for executing the code that interfaces with the API.

- **Sensor:** A sensor, like a motion sensor or any other relevant sensor, is essential to collect data or trigger events that will interact with the API.

- **API Documentation:** Access to the API documentation is crucial. It provides information on how to connect to and use the API.

- **Computer:** You'll require a computer to write, upload, and monitor the code that interacts with the API.

- **Internet Connection:** To access and communicate with the API, you'll need an internet connection.

- **Development Environment:** Install an Integrated Development Environment (IDE) for your Arduino, such as Arduino IDE or PlatformIO, to write, test, and upload your code.

By gathering these materials, you'll be well-equipped to integrate the API into your Arduino and enhance the functionality of your smart heater lamp.

## Step 1: Setting Up Your Development Environment

Before I begin creating the product, I need to decide which API to use for the product. I have explored various websites that offer the API I'm looking for. 

I am searching for an API that monitors local weather.

- **OpenWeatherMap:** OpenWeatherMap provides various APIs for weather information, including current weather conditions, forecasts, and historical data.
![large](https://github.com/Alexiatech/Manual-IoT/assets/118124953/2537e29c-dbe8-4d11-a55f-9bb176941b45)


- **Meteomatics the Weather Channel API:** The Weather Channel offers APIs with comprehensive weather information, including forecasts, radar images, and maps.
![68747470733a2f2f7374617469632e6d6574656f6d61746963732e636f6d2f6d6574656f6d61746963732d6c6f676f2e706e67](https://github.com/Alexiatech/Manual-IoT/assets/118124953/802df481-e93e-425c-95f5-2e767b801457)

- **AccuWeather API:** AccuWeather offers accurate weather information through its API, including current conditions, forecasts, and weather maps.

![aw-logo-og-meta](https://github.com/Alexiatech/Manual-IoT/assets/118124953/124c3f32-e892-4cac-9806-050739ff9eb3)

After reviewing all three websites, I have concluded that **OpenWeatherMap** is the best fit for this project.




## Step 2: Understanding the API

In this section, we'll explain the chosen API, its features, and how it will enhance the functionality of your smart heater lamp.

### Integrating the API Using a Tutorial

I've come across a valuable YouTube tutorial that provides a step-by-step guide on how to integrate the API into the Arduino. You can watch this tutorial for comprehensive guidance.

[Watch the tutorial here](https://www.youtube.com/watch?v=AsNh1Z-iihw)

### Connecting Arduino ESP32 to Wi-Fi and Retrieving Weather Data via API

**Step 1: Wi-Fi Connection**
Imagine your Arduino ESP32 as a traveler looking for a network to connect to. It searches for the Wi-Fi network's SSID (name) and, once found, uses the secret Wi-Fi password to gain access. Now it's connected to your local network.

**Step 2: HTTP Request**
Our traveler decides to send a message to a distant server, the API, using an HTTP request. This message, in the form of a URL, tells the API what data it wants. For weather data, the URL might say, "Tell me the weather at my location."

**Step 3: Sending the Request**
With the message prepared, the Arduino ESP32 sends it to the API's server using its newfound Wi-Fi connection. It's like sending a letter to a pen pal.

**Step 4: API Response**
The API server receives the message and understands that our traveler wants weather data. It gathers the information and sends back a response. It's as if the traveler's pen pal has written back with the requested details.

**Step 5: Data Parsing**
Now, the Arduino ESP32 receives the response, but it's like receiving a book with all the weather data of the world. To find what it needs, our traveler reads through the book (parses the data) to get specific information, like temperature, humidity, and conditions for the traveler's location.

**Step 6: Displaying the Data**
With the desired weather data in hand, the Arduino ESP32 decides how to show it. It could be on a screen, spoken through a speaker, or sent through the airwaves via radio signals. Our traveler can now understand and use the weather information.

And that's how the Arduino ESP32 connects to Wi-Fi, chats with the API, and brings back the weather news from around the world to display it in a way you prefer.
<img width="920" alt="Screenshot 2023-10-30 at 15 31 47" src="https://github.com/Alexiatech/Manual-IoT/assets/118124953/cd9f7284-88f1-4b7e-bdad-6d527679af68">
copy the API code on this site and i will explain the furter steps after i guid you to my code. 

## Step 3: Arduino Code Implementation

Thanks to a YouTube tutorial, I now understand how to implement the API in my code.

### Step 1

Begin by navigating to the website [OpenWeatherMap](https://openweathermap.org).

- At the top of the page, click on **API**.
![IoTim1](https://github.com/Alexiatech/Manual-IoT/assets/118124953/74162f51-84dd-4ad0-88ec-e0df5384b1a2)


This will take you to a page. Scroll down until you find **Current & Forecast weather data collection**, and under that, you will see the API for Current Weather Data. Click on **API doc**.
![IoTim2](https://github.com/Alexiatech/Manual-IoT/assets/118124953/63f436d6-b930-4f95-9ddd-dca16398a4ae)


Here, you'll find a page that explains how to add the API to your code.
<img width="1438" alt="Screenshot 2023-10-30 at 14 48 22" src="https://github.com/Alexiatech/Manual-IoT/assets/118124953/2e9d2554-b557-4256-a837-f43e109ec5fa">


You'll learn how to write and upload the Arduino code to connect with the API. We'll break down the code line by line for easy understanding.

## Step 4: Testing and Troubleshooting

To kick off the API code, I needed to have a code that allows the sensor and light to function. I found this code through a combination of Google and ChatGPT.

```cpp
#include <Adafruit_NeoPixel.h>  // Include the Adafruit NeoPixel library
#include <Ultrasonic.h>         // Include the Grove Ultrasonic Ranger library

#define PIN_LED        5       // Pin for the LED strip
#define NUM_LEDS       15      // Number of LEDs in the strip
#define TRIGGER_PIN    D8      // Trig pin of the ultrasonic sensor
#define ECHO_PIN       D7      // Echo pin of the ultrasonic sensor
#define MAX_DISTANCE   200     // Maximum detection distance in centimeters

Adafruit_NeoPixel strip = Adafruit_NeoPixel(NUM_LEDS, PIN_LED, NEO_GRB + NEO_KHZ800);
Ultrasonic ultrasonic(TRIGGER_PIN, ECHO_PIN);

void setup() {
  strip.begin();
  strip.show(); // Initialize LED strip

  Serial.begin(115200);

  // Wait for serial monitor to open
  while (!Serial);

  Serial.println("Ultrasonic Sensor Test");
}

void loop() {
  long distance = ultrasonic.MeasureInCentimeters();

  if (distance < MAX_DISTANCE) {
    // Hand in the vicinity of the ultrasonic sensor
    setColor(strip.Color(255, 69, 0)); // Orange color
    strip.show();
  } else {
    // Hand not in the vicinity of the ultrasonic sensor
    setColor(strip.Color(0, 0, 0)); // Turn off
    strip.show();
  }
}

void setColor(uint32_t color) {
  for (int i = 0; i < NUM_LEDS; i++) {
    strip.setPixelColor(i, color);
  }
}
```

// I changed this line to see if the error is resolved.
long distance = ultrasonic.read(); // Use 'read' instead of 'MeasureInCentimeters'

// I kept receiving the same error, so I looked into possible solutions.

I encountered an error message while uploading my code to an ESP8266 board. In this specific case, it seemed to be related to the library I was using, Ultrasonic. The error message indicated that the "Ultrasonic" class didn't have a function named "MeasureInCentimeters."

This error can occur for various reasons:

1. You might have installed the wrong version of the Ultrasonic library, which doesn't have the expected functions.

2. It's possible that the function name has changed in a newer version of the library.

To address this issue, you can try the following:

- Check if you have the correct version of the Ultrasonic library installed. You can attempt to use an older version of the library if available, which includes the "MeasureInCentimeters" function.

- Consult the library's documentation or examples to see if there have been changes in function names or how to use the library.

- If you're uncertain about which function to use, you can search through the library files or study the examples to find the correct function name and parameters.

Make sure to use the right function name and parameters to resolve this error. If you have specific code where this error occurs, please share it here, so I can provide more targeted assistance.

I examined the library, but it didn't indicate any issues. So, I couldn't make progress with that approach.

To test if the API works with this code, I'll continue with that step.

1. First, I've created a `config.h` file where I've added my personal Wi-Fi password. I included this file in my code.

2. After adding `config.h`, I checked if there were any error messages or if the program was running without issues.

3. The error message I received was related to the memory usage of my program on the ESP8266. It appears that my program is using too much memory, which can lead to issues such as program errors or crashes.

4. I then added the API for weather data with this code:

```cpp
https://api.openweathermap.org/data/2.5/weather?lat={lat}&lon={lon}&appid={API key}
```
However, I needed an API key, so I created an account on the website. I generated an API key named AlexiaIoT.
<img width="1436" alt="Screenshot 2023-10-30 at 21 10 21" src="https://github.com/Alexiatech/Manual-IoT/assets/118124953/f08d7f32-ff3f-4a77-bded-07ebd697ea2a">

I added this API key to my code:
```cpp
#include <Adafruit_NeoPixel.h>
#include <Ultrasonic.h>
#include "config.h"
#include <ESP8266HTTPClient.h>

#define PIN_LED        5
#define NUM_LEDS       15
#define TRIGGER_PIN    D8
#define ECHO_PIN       D7
#define MAX_DISTANCE   200

Adafruit_NeoPixel strip = Adafruit_NeoPixel(NUM_LEDS, PIN_LED, NEO_GRB + NEO_KHZ800);
Ultrasonic ultrasonic(TRIGGER_PIN, ECHO_PIN);

void setup() {
  // Initialize LED strip, Serial monitor, and connect to Wi-Fi.
  // Wait for Wi-Fi connection to be established.

  // ...
}

void loop() {
  long distance = ultrasonic.read();

  if (distance < MAX_DISTANCE) {
    // Hand near the ultrasonic sensor
    setColor(strip.Color(255, 69, 0));
    strip.show();

    // Retrieve weather information using the API
    getWeatherData();
  } else {
    // Hand not near the ultrasonic sensor
    setColor(strip.Color(0, 0, 0));
    strip.show();
  }
}

void setColor(uint32_t color) {
  // Set LED strip color

  // ...
}

void getWeatherData() {
  HTTPClient http;
  String weatherAPI = "https://api.openweathermap.org/data/2.5/weather?lat={lat}&lon={lon}&appid=" + API_KEY; // Replace {lat} and {lon} with the correct values

  int httpCode = http.GET(weatherAPI);

  if (httpCode > 0) {
    String payload = http.getString();
    Serial.println("Weather data received:");
    Serial.println(payload);
  } else {
    Serial.println("Error fetching weather data.");
  }

  http.end();
}
```
After making these changes, I rechecked the code to see if there were any errors.
The code couldn't find the API key on the website. This might be because the device wasn't connecting to Wi-Fi, so I wasn't able to determine if the API was working or not.
After encountering this issue, I decided to stop and document my progress. Hopefully, this can help someone else with their code.

Feel free to copy and paste this markdown into your documentation or wherever it's needed.


## Conclusion

n this manual, we have walked through the process of creating a project using an ESP8266, an ultrasonic sensor, and an LED strip. The objective was to build a system that detects the presence of a hand using the ultrasonic sensor and responds by illuminating an LED strip with an light.

During the process, we encountered a memory usage issue on the ESP8266, which can lead to program errors or crashes. This issue highlights the importance of optimizing the code for memory efficiency.

However, we encountered difficulties in connecting to the API due to Wi-Fi connectivity issues. This highlighted the significance of reliable Wi-Fi connectivity for IoT projects.

In conclusion, this manual provides valuable insights into creating an IoT project using an ESP8266, ultrasonic sensor, and LED strip. It also demonstrates the importance of optimizing memory usage and ensuring reliable Wi-Fi connectivity for successful IoT applications. While the project has been documented up to this point, further troubleshooting and testing are recommended to achieve a fully functional IoT system.

We hope this manual serves as a helpful starting point for your IoT endeavors, and it provides a foundation for expanding and customizing your own projects.