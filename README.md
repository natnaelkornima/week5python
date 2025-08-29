# 🦸‍♀️ Object-Oriented Programming Assignment

A comprehensive Python project demonstrating core OOP concepts including classes, inheritance, polymorphism, and encapsulation through fun Superhero and Vehicle examples!

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Class Structure](#class-structure)
- [Code Examples](#code-examples)
- [Assignment Requirements](#assignment-requirements)
- [Learning Outcomes](#learning-outcomes)
- [Contributing](#contributing)

## 🎯 Overview

This project contains two main assignments that explore fundamental Object-Oriented Programming concepts:

1. **Assignment 1**: Custom class design with a Superhero theme featuring inheritance
2. **Assignment 2**: Polymorphism demonstration using different Vehicle types

## ✨ Features

### 🦸‍♂️ Superhero Classes
- Base `Superhero` class with energy management
- `FlyingHero` subclass with aerial abilities
- `TechHero` subclass with gadget-based powers
- Inheritance and method specialization

### 🚗 Vehicle Classes (Polymorphism Demo)
- Base `Vehicle` class with common attributes
- `Car`, `Plane`, `Boat`, and `Bicycle` subclasses
- Each class implements `move()` method differently
- Demonstrates polymorphism in action

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/natnaelkornimma/week5python.git
   cd week5python
   ```

2. **Requirements**
   - Python 3.6 or higher
   - No external dependencies required!

3. **Run the program**
   ```bash
   python week5python.py
   ```

## 📁 Project Structure

```
week5python/
│
├── week5python.py      # Main program file
├── README.md             # This file
└── LICENSE              # MIT License (optional)
```

## 💻 Usage

### Running the Complete Demo
```bash
python week5python.py
```

### Creating Your Own Instances

```python
# Create a superhero
hero = FlyingHero("Superman", "Clark Kent", 95, "Super Strength", 50000)
hero.introduce()
hero.fly()

# Create vehicles for polymorphism
car = Car("Tesla", 155, "Electric", 4)
plane = Plane("Boeing 747", 570, "Jet Fuel", 45000)

# Demonstrate polymorphism
vehicles = [car, plane]
for vehicle in vehicles:
    vehicle.move()  # Each calls a different implementation!
```

## 🏗️ Class Structure

### Assignment 1: Superhero Hierarchy

```
Superhero (Base Class)
├── FlyingHero
└── TechHero
```

**Superhero Class**
- **Attributes**: `name`, `real_name`, `power_level`, `primary_power`, `energy`, `is_active`
- **Methods**: `introduce()`, `use_power()`, `rest()`, `get_status()`

**FlyingHero Class** (Inherits from Superhero)
- **Additional Attributes**: `max_altitude`, `is_flying`
- **Additional Methods**: `fly()`, `land()`

**TechHero Class** (Inherits from Superhero)
- **Additional Attributes**: `gadget_count`, `gadgets_used`
- **Additional Methods**: `use_gadget()`, `recharge_gadgets()`

### Assignment 2: Vehicle Polymorphism

```
Vehicle (Base Class)
├── Car
├── Plane
├── Boat
└── Bicycle
```

**Vehicle Class**
- **Attributes**: `name`, `speed`, `fuel_type`
- **Methods**: `move()`, `fuel_up()`

**Subclasses** (Each overrides `move()` method)
- **Car**: Driving behavior 🚗
- **Plane**: Flying behavior ✈️
- **Boat**: Sailing behavior 🚢
- **Bicycle**: Pedaling behavior 🚲

## 📝 Code Examples

### Creating and Using Superheroes

```python
# Create different types of heroes
superman = FlyingHero("Superman", "Clark Kent", 95, "Super Strength", 50000)
ironman = TechHero("Iron Man", "Tony Stark", 85, "Powered Armor", 10)

# Use their abilities
superman.fly()  # Unique to FlyingHero
ironman.use_gadget("Repulsor Ray")  # Unique to TechHero

# Common superhero methods
superman.use_power()
ironman.rest()
```

### Demonstrating Polymorphism

```python
# Create different vehicles
vehicles = [
    Car("Tesla", 155, "Electric", 4),
    Plane("Boeing 747", 570, "Jet Fuel", 45000),
    Boat("Yacht", 25, "Diesel", "ocean"),
    Bicycle("Mountain Bike", 15)
]

# Same method call, different behaviors!
for vehicle in vehicles:
    vehicle.move()  # Each prints different movement description
```

## 📚 Assignment Requirements

### ✅ Assignment 1 Requirements Met
- [x] Created custom class (`Superhero`)
- [x] Added attributes and methods
- [x] Used constructors for initialization
- [x] Implemented inheritance layer (`FlyingHero`, `TechHero`)
- [x] Demonstrated polymorphism and encapsulation

### ✅ Assignment 2 Requirements Met
- [x] Created base class with `move()` method
- [x] Multiple subclasses override `move()` differently
- [x] Demonstrated polymorphism in action
- [x] Each class has unique movement behavior

## 🎓 Learning Outcomes

After running this code, you'll understand:

1. **Class Design**: How to create classes with attributes and methods
2. **Constructors**: Using `__init__` to initialize objects
3. **Inheritance**: How child classes inherit from parent classes
4. **Method Overriding**: How subclasses can customize inherited methods
5. **Polymorphism**: How the same method can behave differently across classes
6. **Encapsulation**: Organizing code into logical, reusable components

## 🏃‍♂️ Quick Start Guide

1. **Download the file**: Save `week5python.py` to your computer
2. **Open terminal/command prompt**: Navigate to the file location
3. **Run the program**: Type `python week5python.py` and press Enter
4. **Watch the magic**: See classes, inheritance, and polymorphism in action!

## 📊 Expected Output

When you run the program, you'll see:
- Superhero introductions and power usage
- Flying and gadget demonstrations
- Vehicle polymorphism showcase
- Energy management and status updates
- Unique methods for each class type

## 🔍 Key Concepts Demonstrated

| Concept | Location | Example |
|---------|----------|---------|
| **Class Creation** | `class Superhero:` | Basic class with attributes and methods |
| **Inheritance** | `class FlyingHero(Superhero):` | Child class inheriting from parent |
| **Polymorphism** | `vehicle.move()` | Same method, different implementations |
| **Encapsulation** | Private attributes | Data and methods bundled together |
| **Constructor** | `def __init__(self):` | Object initialization |
| **Method Override** | `def move(self):` in subclasses | Customizing inherited behavior |

## 🤝 Contributing

We welcome contributions! Here's how you can help:

1. **Fork the repository**
2. **Create a feature branch**
   ```bash
   git checkout -b feature/amazing-feature
   ```
3. **Make your changes**
4. **Commit your changes**
   ```bash
   git commit -m 'Add some amazing feature'
   ```
5. **Push to the branch**
   ```bash
   git push origin feature/amazing-feature
   ```
6. **Open a Pull Request**

### Ideas for contributions:
- Add new superhero types
- Create additional vehicle classes  
- Extend functionality with new methods
- Improve the demonstration output
- Add error handling and validation
- Write unit tests

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Your Name** - [GitHub Profile](https://github.com/yourusername)

## 🙏 Acknowledgments

- Thanks to all contributors
- Inspired by real-world OOP teaching examples
- Educational content designed for Python learners

## 🔗 Links

- [Python Official Documentation](https://docs.python.org/3/)
- [OOP Concepts Tutorial](https://realpython.com/python3-object-oriented-programming/)
- [PEP 8 Style Guide](https://www.python.org/dev/peps/pep-0008/)

## 💡 Learning Resources

- **Beginner**: Start with the `Superhero` base class
- **Intermediate**: Explore inheritance with `FlyingHero` and `TechHero`  
- **Advanced**: Study polymorphism in the vehicle demonstration

## 📊 Repository Stats

![GitHub stars](https://img.shields.io/github/stars/yourusername/oop-assignment?style=social)
![GitHub forks](https://img.shields.io/github/forks/yourusername/oop-assignment?style=social)
![GitHub issues](https://img.shields.io/github/issues/yourusername/oop-assignment)

## 🎉 Congratulations!

You've successfully implemented core OOP concepts! This project demonstrates how object-oriented programming makes code more organized, reusable, and maintainable. Perfect for learning and teaching fundamental programming concepts!
