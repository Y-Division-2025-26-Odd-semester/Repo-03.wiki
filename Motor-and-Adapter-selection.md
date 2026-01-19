MOTOR SIZING CALCULATIONS

# Smart Agriculture Robot – Motor Selection & Power Calculations

## 1. Rear Wheel Drive (Locomotion) – 2 × 30 RPM DC Motors

Total mass supported ≈ 532.51 g  
Total force = 5325.1 N  

Coefficient of friction = 0.13  

Net tractive force  
F = μ × W  
F = 0.13 × 5325.1  
F = 692.26 N  

Back driving torque required = 250 N-mm  
Factor of Safety (FOS) = 1.5  

Total torque required  
T = 250 × 1.5 = 375 N-mm  

**Selected Motor:**  
30 RPM DC Geared Motors (2 Nos.)  
Used for rear wheel drive and forward/backward motion of the robot.

---

## 2. Soil Moisture Sensor Mechanism (Rack & Pinion) – 10 RPM DC Motor

Mass of base plate = 1.19 × 57.6 = 68.544 g  
Mass of side plates = 0.74 × 2 = 1.48 g  
Mass of threaded rod = 8.73 × 24.72 = 215 g  
Mass of plain rod = 8.03 × 23.55 = 189 g  
Mass of motor mounting plate = 1.19 × 5.22 = 6.21 g  
Mass of sensor holder plate = 39.04 g  

Total mass ≈ 538.31 g  
Total force = 5383.1 N  

Coefficient of friction = 0.13  

Horizontal force  
F = 0.13 × 5383.1 = 699.80 N  

Back driving torque required = 275 N-mm  
Factor of Safety = 1.5  

Total torque required  
T = 275 × 1.5 = 413 N-mm  

**Selected Motor:**  
10 RPM DC Geared Motor  
Used for rack and pinion movement to insert and retract the soil moisture sensor.

---

## 3. Plough Lift Mechanism – 3.5 RPM DC Motor

Total mass lifted = 58.08 g  
Total force = 569.76 N  

Required torque = 0.04 N-m  

**Selected Motor:**  
3.5 RPM High Torque DC Motor  
Used for vertical lifting and lowering of the plough.

---

## 4. Seed Hopper Sliding Plate – 5V Stepper Motor

A 5V stepper motor is used to slide the seed gate plate in the hopper.  
This provides precise control of seed flow and prevents uncontrolled discharge.  
The holding torque of the stepper motor ensures the plate remains in position.

---

## 5. Irrigation System – 12V DC Water Pump

A 12V DC water pump is used for sprinkling and drip irrigation.  
The pump is controlled using a relay module and provides sufficient flow rate and pressure for field watering.

---

## 6. Power Supply Selection

### 12V Adapter

Used for:
- 30 RPM DC Motors (2 Nos.)
- 10 RPM DC Motor
- 3.5 RPM DC Motor
- 12V Water Pump

Rated Adapter: 12V, 2A  

Power:  
P = V × I = 12 × 2 = 24 W  

### 5V Adapter

Used for:
- ESP32 Microcontroller
- 5V Stepper Motor
- Sensors and Buzzer

Rated Adapter: 5V, 2A  

Power:  
P = V × I = 5 × 2 = 10 W  

---

## Conclusion

Based on torque, load, and safety factor calculations, the selected motors and power supplies are sufficient for:

- Robot locomotion  
- Soil moisture sensor insertion  
- Plough lifting  
- Seed dispensing  
- Water sprinkling  

The combination of DC geared motors, a stepper motor, and a dual power supply system (12V and 5V) ensures reliable and efficient operation of the Smart Agriculture Robot.