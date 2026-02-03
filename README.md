# Groundwater-Testing-Kit
// Include necessary libraries
#include <OneWire.h>
#include <DallasTemperature.h>

// Pin Definitions
#define PH_PIN A0          // pH sensor analog pin
#define TDS_PIN A1         // TDS sensor analog pin
#define TEMP_PIN 2         // DS18B20 Temperature sensor pin

// Temperature sensor setup
OneWire oneWire(TEMP_PIN);
DallasTemperature sensors(&oneWire);

// Function to read pH sensor
float readPH() {
  int sensorValue = analogRead(PH_PIN);
  // Convert analog value (0-1023) to voltage (0-5V)
  float voltage = sensorValue * 5.0 / 1023.0;
  // Convert voltage to pH value (assuming calibration: pH = 3.5 * voltage + 0.0)
  float pHValue = 3.5 * voltage; 
  return pHValue;
}

// Function to read TDS sensor
float readTDS() {
  int sensorValue = analogRead(TDS_PIN);
  float voltage = sensorValue * 5.0 / 1023.0;
  // Convert voltage to TDS value (ppm)
  float tdsValue = (133.42 * voltage * voltage * voltage - 255.86 * voltage * voltage + 857.39 * voltage) * 0.5; 
  return tdsValue;
}

void setup() {
  Serial.begin(9600);
  sensors.begin();
  Serial.println("Groundwater Quality Testing Kit");
}

void loop() {
  // Read temperature
  sensors.requestTemperatures(); 
  float temperatureC = sensors.getTempCByIndex(0);
  
  // Read pH
  float pH = readPH();
  
  // Read TDS
  float tds = readTDS();
  
  // Display results
  Serial.print("Temperature (°C): ");
  Serial.print(temperatureC);
  Serial.print("\t pH: ");
  Serial.print(pH);
  Serial.print("\t TDS (ppm): ");
  Serial.println(tds);
  
  delay(2000); // Wait 2 seconds before next reading
}
