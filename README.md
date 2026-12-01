# EXP NO: 6 – AI-ASSISTED PROGRAMMING AND DEBUGGING

**DATE:** 01-12-2026  
**REGISTER NUMBER:** 21222504047

---

## AIM

To write and implement Python code that integrates with multiple AI tools to automate API interactions, compare outputs, and generate actionable insights. To explore AI-assisted programming and debugging using multiple AI tools.

## AI TOOLS REQUIRED

- ChatGPT
- Google Gemini
- Microsoft Copilot
- Python 3
- C Compiler
- Java JDK
- VS Code / Google Colab

## 1. EXPLANATION

AI-assisted programming uses Artificial Intelligence tools to generate, debug, optimize, and test computer programs.

In this experiment, different AI tools are used to generate Python, C, and Java programs for the same problem. The generated programs are analyzed, bugs are identified, code is optimized, and unit tests are created.

The experiment also compares manual programming with AI-assisted programming.

## 2. SELECTED APPLICATION

**Project Title: Smart Manufacturing Machine Monitoring System**

### Problem Statement

Manufacturing industries need to monitor machines continuously to prevent equipment failures and reduce downtime. Manual monitoring takes time and may not identify machine problems early.

The proposed application monitors machine temperature, vibration, and energy consumption. It identifies abnormal conditions and generates warning messages.

### Objectives

1. Monitor machine temperature.
2. Detect abnormal vibration.
3. Monitor energy consumption.
4. Generate alerts when abnormal values are detected.
5. Improve machine monitoring efficiency.

## 3. PERSONA PATTERN PROMPT

**Prompt:**

Act as an experienced Software Programmer and AI Engineer. Develop a Smart Manufacturing Machine Monitoring System using Python, C, and Java. The system should monitor machine temperature, vibration, and energy consumption. Generate separate programs in all three languages. Identify possible bugs, optimize the code, explain time and space complexity, and generate unit test cases. Compare the advantages and disadvantages of each implementation.

## 4. PYTHON PROGRAM

### Code

```python
class MachineMonitor:

    def __init__(self, temperature, vibration, energy):
        self.temperature = temperature
        self.vibration = vibration
        self.energy = energy

    def check_status(self):

        print("SMART MACHINE MONITORING")
        print("------------------------")

        print("Temperature:", self.temperature, "C")
        print("Vibration:", self.vibration, "mm/s")
        print("Energy:", self.energy, "W")

        if self.temperature > 80:
            print("Warning: High Temperature")

        if self.vibration > 7:
            print("Warning: High Vibration")

        if self.energy > 400:
            print("Warning: High Energy Consumption")

        if (self.temperature <= 80 and
            self.vibration <= 7 and
            self.energy <= 400):
            print("Machine Status: NORMAL")


machine = MachineMonitor(85, 8.5, 450)
machine.check_status()
```

### Expected Output

```text
SMART MACHINE MONITORING
------------------------
Temperature: 85 C
Vibration: 8.5 mm/s
Energy: 450 W
Warning: High Temperature
Warning: High Vibration
Warning: High Energy Consumption
```

## 5. C PROGRAM

### Code

```c
#include <stdio.h>

int main() {

    int temperature = 85;
    float vibration = 8.5;
    int energy = 450;

    printf("SMART MACHINE MONITORING\n");
    printf("------------------------\n");

    printf("Temperature: %d C\n", temperature);
    printf("Vibration: %.2f mm/s\n", vibration);
    printf("Energy: %d W\n", energy);

    if (temperature > 80)
        printf("Warning: High Temperature\n");

    if (vibration > 7)
        printf("Warning: High Vibration\n");

    if (energy > 400)
        printf("Warning: High Energy Consumption\n");

    if (temperature <= 80 &&
        vibration <= 7 &&
        energy <= 400)
        printf("Machine Status: NORMAL\n");

    return 0;
}
```

### Expected Output

```text
SMART MACHINE MONITORING
------------------------
Temperature: 85 C
Vibration: 8.50 mm/s
Energy: 450 W
Warning: High Temperature
Warning: High Vibration
Warning: High Energy Consumption
```

## 6. JAVA PROGRAM

### Code

```java
class MachineMonitor {

    public static void main(String[] args) {

        int temperature = 85;
        double vibration = 8.5;
        int energy = 450;

        System.out.println("SMART MACHINE MONITORING");
        System.out.println("------------------------");

        System.out.println("Temperature: " + temperature + " C");
        System.out.println("Vibration: " + vibration + " mm/s");
        System.out.println("Energy: " + energy + " W");

        if (temperature > 80)
            System.out.println("Warning: High Temperature");

        if (vibration > 7)
            System.out.println("Warning: High Vibration");

        if (energy > 400)
            System.out.println("Warning: High Energy Consumption");

        if (temperature <= 80 &&
            vibration <= 7 &&
            energy <= 400)
            System.out.println("Machine Status: NORMAL");
    }
}
```

### Expected Output

```text
SMART MACHINE MONITORING
------------------------
Temperature: 85 C
Vibration: 8.5 mm/s
Energy: 450 W
Warning: High Temperature
Warning: High Vibration
Warning: High Energy Consumption
```

## 7. BUG IDENTIFICATION AND DEBUGGING

During code analysis, the following possible problems were identified.

| Bug | Description | Solution |
|---|---|---|
| Incorrect threshold | Wrong sensor limit may generate incorrect alerts | Use correct threshold values |
| Invalid input | Negative sensor values may be accepted | Add input validation |
| Missing data | Sensor readings may be unavailable | Handle missing values |
| Incorrect condition | Wrong logical operators may affect results | Check conditional statements |
| Data type error | Incorrect data types may cause errors | Use suitable data types |

### Improved Python Code with Input Validation

```python
def monitor_machine(temperature, vibration, energy):

    if temperature < 0 or vibration < 0 or energy < 0:
        print("Invalid Sensor Data")
        return

    if temperature > 80:
        print("High Temperature Alert")

    if vibration > 7:
        print("High Vibration Alert")

    if energy > 400:
        print("High Energy Alert")

    if temperature <= 80 and vibration <= 7 and energy <= 400:
        print("Machine Status: NORMAL")


monitor_machine(85, 8.5, 450)
```

## 8. CODE OPTIMIZATION

Code optimization improves program efficiency, readability, and maintainability.

The following improvements can be applied:

1. Use functions to avoid repeated code.
2. Validate input values before processing.
3. Use meaningful variable names.
4. Avoid unnecessary calculations.
5. Use suitable data structures.
6. Handle invalid and missing sensor readings.

## 9. TIME AND SPACE COMPLEXITY

The monitoring program checks three sensor values using a fixed number of conditional statements.

**Time Complexity:** O(1)

**Space Complexity:** O(1)

Explanation:

- The program performs a fixed number of comparisons.
- It uses only a fixed number of variables.
- Memory usage does not increase with input size.

## 10. UNIT TESTING

Unit testing checks whether individual program functions work correctly.

### Python Unit Test Code

```python
import unittest

def check_machine(temperature, vibration, energy):

    if temperature < 0 or vibration < 0 or energy < 0:
        return "Invalid Sensor Data"

    if temperature > 80 or vibration > 7 or energy > 400:
        return "Warning"

    return "NORMAL"


class TestMachineMonitor(unittest.TestCase):

    def test_normal_condition(self):
        self.assertEqual(
            check_machine(50, 3, 200),
            "NORMAL"
        )

    def test_high_temperature(self):
        self.assertEqual(
            check_machine(90, 3, 200),
            "Warning"
        )

    def test_high_vibration(self):
        self.assertEqual(
            check_machine(50, 9, 200),
            "Warning"
        )

    def test_high_energy(self):
        self.assertEqual(
            check_machine(50, 3, 500),
            "Warning"
        )

    def test_invalid_data(self):
        self.assertEqual(
            check_machine(-10, 3, 200),
            "Invalid Sensor Data"
        )


if __name__ == "__main__":
    unittest.main()
```

### Expected Output

```text
Ran 5 tests

OK
```

## 11. MULTIPLE AI TOOLS COMPARISON

The same programming problem can be given to different AI tools to generate and analyze the code.

| AI Tool | Main Purpose | Advantages |
|---|---|---|
| ChatGPT | Code generation and debugging | Detailed explanations and debugging |
| Google Gemini | Code generation and analysis | Multiple approaches and explanations |
| Microsoft Copilot | Programming assistance | Code suggestions and development support |

### Comparison of Programming Languages

| Criteria | Python | C | Java |
|---|---|---|---|
| Syntax | Simple | Moderate | Moderate |
| Execution | Interpreted | Compiled | Compiled to bytecode |
| Memory Management | Automatic | Manual | Automatic |
| Development Speed | High | Moderate | Moderate |
| Application | AI and Automation | Embedded Systems | Enterprise Applications |

*Note: The comparison describes general language characteristics. Actual AI tool performance must be evaluated by running the same prompts and testing their generated code.*

## 12. MANUAL CODING VS AI-ASSISTED CODING

| Criteria | Manual Coding | AI-Assisted Coding |
|---|---|---|
| Code Generation | Written manually | Generated using AI |
| Development Time | Usually more | Usually less |
| Debugging | Manual identification | AI-assisted identification |
| Code Explanation | Developer explains | AI can explain |
| Optimization | Manual improvement | AI suggestions |
| Testing | Written manually | AI can generate test cases |

### Observation

AI-assisted programming reduces development time and helps identify possible errors. It also generates code in multiple programming languages.

However, AI-generated code must be checked and tested before practical implementation. Manual programming is important for understanding program logic and verifying correctness.

## 13. CODE QUALITY ANALYSIS

The generated Python, C, and Java programs were analyzed based on the following criteria:

- Readability
- Correctness
- Maintainability
- Efficiency
- Error Handling
- Testing Support

Python provides simple syntax and faster development. C provides better control over hardware resources. Java provides object-oriented structure and platform independence.

## 14. FINAL SELECTED APPROACH

**Selected Approach: AI-Assisted Programming with Manual Verification**

This approach combines AI-based code generation, debugging, optimization, and unit testing with manual verification to produce reliable programs.

## 15. CONCLUSION

In this experiment, AI-assisted programming and debugging were explored using ChatGPT, Google Gemini, and Microsoft Copilot.

Programs were generated using Python, C, and Java for a Smart Manufacturing Machine Monitoring System. The programs were analyzed for bugs, optimized, and tested using unit test cases.

The experiment demonstrates that AI tools can reduce programming effort, improve debugging, and support code optimization. However, manual verification is necessary to ensure code quality, accuracy, and reliability.

## OUTPUT

Python, C, and Java programs were generated for the selected application. Debugging, code optimization, complexity analysis, and unit testing were demonstrated.

## RESULT

The corresponding prompt was executed successfully, and AI-assisted programming and debugging were implemented and analyzed.

---

**TECHNOLOGIES USED:** Python, C, Java, ChatGPT, Google Gemini, Microsoft Copilot, AI-Assisted Programming, Unit Testing.

**DOMAIN:** Artificial Intelligence and Software Development.
