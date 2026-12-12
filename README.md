# Embedded-Robot-Journey
Non-blocking scheduling with millis() vs. delay() 
# Embedded & Robotics Software Engineering Journey

Welcome to my daily learning and project log. My goal is to master Embedded Systems, RTOS, and Edge AI for robotics, targeting international opportunities (e.g., Netherlands).

---

## 📅 Daily Progress Log

### 🚀 Day 1: Non-Blocking Timing in Embedded Systems
- **Core Concept:** Understood why `delay()` is a blocking anti-platform in real-time robotics and learned how to implement non-blocking timing using `millis()`.
- **Hardware / Target:** ESP32 Microcontroller
- **Simulation Environment:** Wokwi
- **Live Simulation Link:** [https://wokwi.com/projects/483189318433646593]
- **Key Takeaway:** The CPU must remain completely unblocked to handle concurrent tasks (such as sensor reading, communication, and motor control simultaneously).

#### 💻 Tested Code:
```cpp
const int ledPin = 5;          // LED pin connected to GPIO 5
unsigned long previousMillis = 0; // Stores the last time LED was updated
const long interval = 500;        // Blinking interval: 500 ms (half a second)

void setup() {
  pinMode(ledPin, OUTPUT);
}

void loop() {
  unsigned long currentMillis = millis();

  // Check if 500ms has passed without blocking the CPU
  if (currentMillis - previousMillis >= interval) {
previousMillis = currentMillis; // Save the current time
int currentState = digitalRead(ledPin);
digitalWrite(ledPin, !currentState); // Toggle the LED state
  }
}
