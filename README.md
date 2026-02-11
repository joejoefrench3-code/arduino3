# arduino3

This board measures the voltage (in volts) of an object, such as the battery in the picture. By the object interacting with a connected wire, the board will read a numerical value (in millivolts).  I had helped assemble several wires onto the board in the appropriate manner.
#include <LiquidCrystal.h>
{
// LCD Pin Definitions
int LCD_PinRS = 8;
int LCD_PinE  = 9;
int LCD_PinD4 = 10;
int LCD_PinD5 = 11;
int LCD_PinD6 = 12;
int LCD_PinD7 = 13;

// ADC Settings
const int resolution = 1024; // 10-bit ADC
const float fullscale = 5.0; // Max voltage (5V)

int counts = 0;
float voltage = 0.0;

LiquidCrystal lcd(LCD_PinRS, LCD_PinE, LCD_PinD4, LCD_PinD5, LCD_PinD6, LCD_PinD7);

void setup() {
  lcd.begin(16, 2);
  lcd.clear();
  lcd.setCursor(5, 0);
  lcd.print("ARDUINO");
  lcd.setCursor(0, 1);
  lcd.print("Voltage: ");
  lcd.setCursor(14, 1);
  lcd.print("V");
}

void loop() {
  readVoltage();
  displayVoltage();
  delay(500);
}

void readVoltage() {
  counts = analogRead(A0);                    // Read ADC value
  voltage = (counts * fullscale) / resolution; // Convert to voltage
}

void displayVoltage() {
  lcd.setCursor(9, 1);
  lcd.print(voltage, 3); // Show 3 decimal places
  lcd.print("    ");     // Clear leftover characters
}
}
