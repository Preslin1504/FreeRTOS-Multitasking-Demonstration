# FreeRTOS-Multitasking-Demonstration
A simple FreeRTOS multitasking project using ESP32 and Wokwi, demonstrating three independent tasks for LED blinking and Serial Monitor output with different delays and priorities.
# FreeRTOS Multitasking Demonstration Using ESP32

A beginner-friendly FreeRTOS demonstration using an ESP32 in the Wokwi simulator.
Three independent tasks run at different intervals:

1. LED 1 toggles every 500 ms.
2. LED 2 toggles every 1000 ms.
3. The Serial Monitor prints a status message every 2000 ms.

## Project objective

Demonstrate task creation, task scheduling, `vTaskDelay()`, different task execution intervals, and basic task priorities.

## Files
#include <Arduino.h>

#define LED1 18
#define LED2 19

// Task 1: LED 1 blinks every 500 ms
void Task1(void *pv) {
  for (;;) {
    digitalWrite(LED1, !digitalRead(LED1));
    vTaskDelay(pdMS_TO_TICKS(500));
  }
}

// Task 2: LED 2 blinks every 1000 ms
void Task2(void *pv) {
  for (;;) {
    digitalWrite(LED2, !digitalRead(LED2));
    vTaskDelay(pdMS_TO_TICKS(1000));
  }
}

// Task 3: Serial Monitor
void Task3(void *pv) {
  unsigned long n = 0;

  for (;;) {
    Serial.print("Task 3: System is running (count ");
    Serial.print(n++);
    Serial.println(")");

    vTaskDelay(pdMS_TO_TICKS(2000));
  }
}

void setup() {
  Serial.begin(115200);

  pinMode(LED1, OUTPUT);
  pinMode(LED2, OUTPUT);

  digitalWrite(LED1, LOW);
  digitalWrite(LED2, LOW);

  xTaskCreate(Task1, "LED1", 2048, NULL, 2, NULL);
  xTaskCreate(Task2, "LED2", 2048, NULL, 2, NULL);
  xTaskCreate(Task3, "Monitor", 3072, NULL, 1, NULL);
}

void loop() {
  vTaskDelay(pdMS_TO_TICKS(1000));
}
#after 200 ms delay
#include <Arduino.h>

#define LED1 18
#define LED2 19

// Task 1: LED 1 blinks every 500 ms
void Task1(void *pv) {
  for (;;) {
    digitalWrite(LED1, !digitalRead(LED1));
    vTaskDelay(pdMS_TO_TICKS(200));
  }
}

// Task 2: LED 2 blinks every 1000 ms
void Task2(void *pv) {
  for (;;) {
    digitalWrite(LED2, !digitalRead(LED2));
    vTaskDelay(pdMS_TO_TICKS(1000));
  }
}

// Task 3: Serial Monitor
void Task3(void *pv) {
  unsigned long n = 0;

  for (;;) {
    Serial.print("Task 3: System is running (count ");
    Serial.print(n++);
    Serial.println(")");

    vTaskDelay(pdMS_TO_TICKS(2000));
  }
}

void setup() {
  Serial.begin(115200);

  pinMode(LED1, OUTPUT);
  pinMode(LED2, OUTPUT);

  digitalWrite(LED1, LOW);
  digitalWrite(LED2, LOW);

  xTaskCreate(Task1, "LED1", 2048, NULL, 2, NULL);
  xTaskCreate(Task2, "LED2", 2048, NULL, 2, NULL);
  xTaskCreate(Task3, "Monitor", 3072, NULL, 1, NULL);
}

void loop() {
  vTaskDelay(pdMS_TO_TICKS(1000));
}
<img width="1120" height="1058" alt="image" src="https://github.com/user-attachments/assets/d169a3e9-9e16-4be4-b7b3-3c3afaae8749" />
<img width="953" height="1015" alt="image" src="https://github.com/user-attachments/assets/e5c20f4b-3d93-48b5-aae7-1c222d6de0b4" />

## Components (simulated)

- ESP32 DevKit board
- 1 red LED
- 1 green LED
- 2 × 220 ohm current-limiting resistors

## Circuit connections

| Component | ESP32 connection |
|---|---|
| LED 1 (red) anode (+), through 220 Ω resistor | GPIO 18 |
| LED 1 cathode (-) | GND |
| LED 2 (green) anode (+), through 220 Ω resistor | GPIO 19 |
| LED 2 cathode (-) | GND |

The `diagram.json` file uses these same GPIO pins. In Wokwi, the Serial Monitor reads the ESP32 USB serial output at **115200 baud**; no extra UART wires are needed.

## How to run in Wokwi

1. Open [Wokwi](https://wokwi.com/).
2. Create a new ESP32 project.
3. Replace the contents of `sketch.ino` with the code in this repository.
4. Replace the contents of `diagram.json` with the circuit file in this repository.
5. Start the simulation.
6. Open the Serial Monitor and set the baud rate to **115200** if it is not selected automatically.

> The ESP32 Arduino framework already runs FreeRTOS. The scheduler starts as part of the framework, so this program does not call `vTaskStartScheduler()`.

## How the program works

| Task | Function | Action | Delay between toggles / messages | Priority |
|---|---|---|---:|---:|
| Task 1 | `Task1` | Toggle LED 1 | 500 ms | 2 |
| Task 2 | `Task2` | Toggle LED 2 | 1000 ms | 2 |
| Task 3 | `Task3` | Print status and counter | 2000 ms | 1 |

`vTaskDelay(pdMS_TO_TICKS(x))` suspends the calling task for approximately `x` milliseconds. It does not pause the other ready tasks.

**Note about blinking:** The delay is the time between each ON/OFF toggle. Therefore, a 500 ms toggle delay gives a complete ON-then-OFF cycle of about 1 second.

## Experiment: change a task delay

1. Run the original program and observe both LEDs and the Serial Monitor.
2. In `Task1`, change:

   ```cpp
   vTaskDelay(pdMS_TO_TICKS(500));
   ```

   to:

   ```cpp
   vTaskDelay(pdMS_TO_TICKS(200));
   ```

3. Run the simulation again.
4. Observe that LED 1 toggles more frequently. LED 2 and the Serial Monitor keep their own delays.
5. Record the observation and take a screenshot.

### Observation

When Task 1's delay was reduced from 500 ms to 200 ms, LED 1 toggled more frequently. Task 2 continued toggling every 1000 ms, and Task 3 continued printing its status message every 2000 ms. This demonstrates that each task can delay independently while FreeRTOS schedules the other tasks.

https://wokwi.com/projects/484306061120247809

## Task priority (basic concept)

A higher-priority task is selected before a lower-priority task when both are ready to run. In this demonstration, LED tasks have priority 2 and the monitor task has priority 1. Since the tasks regularly call `vTaskDelay()`, they give other tasks opportunities to run. Changing priority may not produce an obvious visual difference in this simple timing demo.

## Expected Serial Monitor output

```text
FreeRTOS Multitasking Started
Task 3: System is running (count 0)
Task 3: System is running (count 1)
Task 3: System is running (count 2)
...
```

The LED tasks may also run without printing messages, so the Serial Monitor mainly shows Task 3's counter.

## Conclusion

The simulation demonstrates three FreeRTOS tasks running with different delays on an ESP32. The LED tasks provide visible output, while the monitor task reports system activity through the Serial Monitor. Changing one task's delay changes that task's toggle rate without changing the configured delays of the other tasks.
