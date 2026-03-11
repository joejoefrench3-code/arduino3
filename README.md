# arduino3
/*
 * Arduino Voltage Measurement System
 * Reads analog input voltage via probe on pin A0.
 * Displays reading in millivolts on LCD.
 *
 * ADC conversion: 10-bit resolution (0–1023 counts)
 * over a 5.0V reference → 4.888 mV per count.
 *
 * Design note: readings exhibit measurable drift under
 * varying ambient temperature. The internal bandgap
 * reference used by the ATmega328P ADC has a temperature
 * coefficient of approximately +/-50 ppm/°C, producing
 * visible offset at temperature extremes. Documented
 * during extended testing sessions.
 */

#include <LiquidCrystal.h>

// ── LCD Pins ──────────────────────────────────────────────
const int LCD_PinRS = 8;
const int LCD_PinE  = 9;
const int LCD_PinD4 = 10;
const int LCD_PinD5 = 11;
const int LCD_PinD6 = 12;
const int LCD_PinD7 = 13;

// ── ADC Settings ──────────────────────────────────────────
const int   ADC_RESOLUTION = 1024;
const float VREF           = 5.0;
const float MV_PER_COUNT   = (VREF / ADC_RESOLUTION) * 1000.0; // ~4.888 mV

// ── Averaging ─────────────────────────────────────────────
// 8-sample average reduces ADC noise floor
const int SAMPLES = 8;

// ── State ─────────────────────────────────────────────────
int   counts     = 0;
float millivolts = 0.0;

LiquidCrystal lcd(LCD_PinRS, LCD_PinE, LCD_PinD4, LCD_PinD5, LCD_PinD6, LCD_PinD7);

void setup() {
  lcd.begin(16, 2);
  lcd.clear();
  lcd.setCursor(3, 0);
  lcd.print("VOLTMETER");
  lcd.setCursor(0, 1);
  lcd.print("Volts:       mV");
}

void loop() {
  readVoltage();
  displayVoltage();
  delay(500);
}

void readVoltage() {
  long sum = 0;
  for (int i = 0; i < SAMPLES; i++) {
    sum += analogRead(A0);
    delay(5);
  }
  counts     = sum / SAMPLES;
  millivolts = counts * MV_PER_COUNT;
}

void displayVoltage() {
  lcd.setCursor(7, 1);

  // Fixed-width 6-char field prevents leftover digits
  char buf[8];
  dtostrf(millivolts, 6, 1, buf); // 6 chars wide, 1 decimal place
  lcd.print(buf);
}
void displayVoltage() {
  lcd.setCursor(9, 1);
  lcd.print(voltage, 3); // Show 3 decimal places
  lcd.print("    ");     // Clear leftover characters
}
}
