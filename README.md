# temp_converter.py
choice = input("Type 'C' to convert Celsius to Fahrenheit or 'F' for Fahrenheit to Celsius: ").upper()

if choice == "C":
    c = float(input("Enter temperature in Celsius: "))
    print(f"{c}°C = {(c * 9/5) + 32}°F")
elif choice == "F":
    f = float(input("Enter temperature in Fahrenheit: "))
    print(f"{f}°F = {(f - 32) * 5/9}°C")
else:
    print("Invalid choice!")
