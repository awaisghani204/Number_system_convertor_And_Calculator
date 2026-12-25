# Number System Converter and Calculator

A menu-driven C console application for converting integers between number systems and performing basic arithmetic operations.

## Features

### Number system converter

- Decimal to binary
- Binary to decimal
- Decimal to octal
- Octal to decimal
- Hexadecimal to binary
- Binary to hexadecimal

### Calculator

- Addition
- Subtraction
- Multiplication
- Division
- Power
- Square root
- Modulo

The program accepts integer input and provides validation for invalid menu choices and division or modulo by zero.

## Requirements

- A C compiler, such as GCC
- A terminal or command prompt

## Build and Run

From the project directory, compile and run the program on Linux or macOS:

```bash
gcc "project_final_1.0 .c" -lm -o number_system_calculator
./number_system_calculator
```

On Windows with GCC installed, run:

```powershell
gcc "project_final_1.0 .c" -lm -o number_system_calculator.exe
.\number_system_calculator.exe
```

## Usage

Start the program and choose an operation from the main menu:

```text
1. Number System Converter
2. Calculator
3. Exit
```

Select a conversion or arithmetic operation, then enter the requested number. Enter `7` in the converter menu or `8` in the calculator menu to return to the main menu.

## Example

Binary-to-decimal conversion:

```text
Please enter a binary number: 1010
Decimal: 10
```

Hexadecimal-to-binary conversion:

```text
Please enter a hexadecimal number: 2A
Binary: 00101010
```

## Project Files

- `project_final_1.0 .c` - Main C source code
- `1st semester project documentation.pdf` - Project documentation
