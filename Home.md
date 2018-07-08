Welcome to the Calculator-Swing wiki!

This is a basic Java calculator program implemented using Swing. The program has no menu bar or the ability to customize it with themes or change calculator mode (Scientific, Programming, etc). All it does is calculate basic mathematical expression :)

You can calculate either integer numbers or precise floating point numbers and the formatted output will be printed out that is easy to read. The program mimics hand-held calculators we use daily, only without all those square roots, MC, M+, M- function added to reduce complexity.

# Programmer's notebook:
- The variables for storing operand1, operand2, and result are of data type double. This guarantees numbers with fractional parts to be printed out as it is.

        Ex: Value of Pi 22/7

- Numbers that are not fractional or has no numbers trailing after the '.' will be formatted as decimal numbers

        Ex: 2.0 + 2.0 will yield 4 (not 4.0)