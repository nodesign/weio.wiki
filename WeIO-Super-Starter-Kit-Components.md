# Sensors

- **Tilt sensor RBS 04 02 00**: A tilt sensor can measure the tilting in often two axes of a reference plane in two axes. In contrast, a full motion would use at least three axes and often additional sensors. One way to measure tilt angle with reference to the earths ground plane, is to use an accelerometer. [Datasheet](http://docs-europe.electrocomponents.com/webdocs/066c/0900766b8066cdef.pdf)  
<p align="center"><img src="https://github.com/manuIO/weioImages/blob/master/tilt-sensor-RBS-04-02-00.jpg"  width="300"></p>

- **Push-Button FSM101**: A push-button or switch is a component which controls the open-ness or closed-ness of an electric circuit. They allow control over current flow in a circuit (without having to actually get in there and manually cut or splice the wires). Switches are critical components in any circuit which requires user interaction or control.
A switch can only exist in one of two states: open or closed. In the off state, a switch looks like an open gap in the circuit. This, in effect, looks like an open circuit, preventing current from flowing.
In the on state, a switch acts just like a piece of perfectly-conducting wire. A short. This closes the circuit, turning the system “on” and allowing current to flow unimpeded through the rest of the system. [Datasheet](http://www.farnell.com/datasheets/921681.pdf)  
<p align="center"><img src="https://github.com/manuIO/weioImages/blob/master/Button-FSM101.jpg" width="300"></p>

- **Photoresistor CE5-09**: A photoresistor or light-dependent resistor (LDR) or photocell is a light-controlled variable resistor. The resistance of a photoresistor decreases with increasing incident light intensity; in other words, it exhibits photoconductivity. A photoresistor can be applied in light-sensitive detector circuits, and light- and dark-activated switching circuits.    
<p align="center"><img src="https://github.com/manuIO/weioImages/blob/master/Photoresistor-CE5-09.jpg" width="300"></p>

- **Potentiometer round P160KN-0QC15B10K**: A potentiometer, informally a pot, is a three-terminal resistor with a sliding or rotating contact that forms an adjustable voltage divider. If only two terminals are used, one end and the wiper, it acts as a variable resistor or rheostat.  
The measuring instrument called a potentiometer is essentially a voltage divider used for measuring electric potential (voltage); the component is an implementation of the same principle, hence its name.  
Potentiometers are commonly used to control electrical devices such as volume controls on audio equipment. Potentiometers operated by a mechanism can be used as position transducers, for example, in a joystick. Potentiometers are rarely used to directly control significant power (more than a watt), since the power dissipated in the potentiometer would be comparable to the power in the controlled load.   
<p align="center"><img src="https://github.com/manuIO/weioImages/blob/master/Potentiometer-round-P160KN-0QC15B10K.jpg" width="300" ></p>

- **Potentiometer linear PTA2043-2015DPB103**: A linear taper potentiometer (linear describes the electrical characteristic of the device, not the geometry of the resistive element) has a resistive element of constant cross-section, resulting in a device where the resistance between the contact (wiper) and one end terminal is proportional to the distance between them. Linear taper potentiometers are used when the division ratio of the potentiometer must be proportional to the angle of shaft rotation (or slider position), for example, controls used for adjusting the centering of the display on an analog cathode-ray oscilloscope. Precision potentiometers have an accurate relationship between resistance and slider position.  
<p align="center"><img src="https://github.com/manuIO/weioImages/blob/master/Potentiometer-Linear-PTA2043-2015DPB103.jpg" width="400" ></p>

- **Vibrations sensor LDTM-028K**: s a flexible component comprising a 28 μm thick piezoelectric PVDF polymer film with screen-printed Ag-ink electrodes, laminated to a 0.125 mm polyester
substrate, and fitted with two crimped contacts.
As the piezo film is displaced from the mechanical neutral axis, bending creates very high strain within the piezopolymer and therefore high voltages are generated. When the assembly is deflected by direct contact, the device acts as a flexible "switch", and the generated output is sufficient to trigger MOSFET or CMOS stages directly. If the assembly is supported by its contacts and left to vibrate "in free space" (with the inertia of the clamped/free beam creating bending stress), the device will behave as an
accelerometer or vibration sensor. Adding mass, or altering the free length of the element by
clamping, can change the resonant frequency and sensitivity of the sensor to suit specific applications. Multi-axis response can be achieved by positioning the mass off center. The LDTM-028K is a vibration sensor where the sensing element comprises a cantilever beam loaded by an additional mass to offer high
sensitivity at low frequencies.  
<p align="center"><img src="https://github.com/manuIO/weioImages/blob/master/Vibrations-sensor-LDTM-028K.jpg" width="400" ></p>

- **Infrared proximity sensor GP2Y0A21YK0F**: A proximity sensor is a sensor able to detect the presence of nearby objects without any physical contact.  
A proximity sensor often emits an electromagnetic field or a beam of electromagnetic radiation (infrared, for instance), and looks for changes in the field or return signal. The object being sensed is often referred to as the proximity sensor's target. Different proximity sensor targets demand different sensors. For example, a capacitive or photoelectric sensor might be suitable for a plastic target; an inductive proximity sensor always requires a metal target.  
<p align="center"><img src="https://github.com/manuIO/weioImages/blob/master/Infrared-proximity-sensor-GP2Y0A21YK0F.jpg" width="400" ></p>

- **Humidity & temperature sensor DHT11**: The DHT11 is a basic, ultra low-cost digital temperature and humidity sensor. It uses a capacitive humidity sensor and a thermistor to measure the surrounding air, and spits out a digital signal on the data pin (no analog input pins needed). Its fairly simple to use, but requires careful timing to grab data. The only real downside of this sensor is you can only get new data from it once every 2 seconds, so when using our library, sensor readings can be up to 2 seconds old.  
<p align="center"><img src="https://github.com/manuIO/weioImages/blob/master/Humidity-temperature-sensor-DHT11.jpg" width="400" ></p>

- **Barometric pressure sensor BMP180**: This precision sensor from Bosch is the best low-cost sensing solution for measuring barometric pressure and temperature. Because pressure changes with altitude you can also use it as an altimeter! The sensor is soldered onto a PCB with a 3.3V regulator, I2C level shifter and pull-up resistors on the I2C pins.  
The BMP180 is the next-generation of sensors from Bosch, and replaces the BMP085. The good news is that it is completely identical to the BMP085 in terms of firmware/software/interfacing - you can use our BMP085 tutorial and any example code/libraries as a drop-in replacement.  
This board is 5V compliant - a 3.3V regulator and a i2c level shifter circuit is included so you can use this sensor safely with 5V logic and power.  
<p align="center"><img src="https://github.com/manuIO/weioImages/blob/master/Barometric-pressure-sensor-BMP180.jpg" width="400" ></p>

- **Rotary encoder 24 positions**: A rotary encoder, also called a shaft encoder, is an electro-mechanical device that converts the angular position or motion of a shaft or axle to an analog or digital code.  
There are two main types: absolute and incremental (relative). The output of absolute encoders indicates the current position of the shaft, making them angle transducers. The output of incremental encoders provides information about the motion of the shaft, which is typically further processed elsewhere into information such as speed, distance, and position. [Datasheet Link](https://www.sparkfun.com/datasheets/Components/TW-700198.pdf)  
<p align="center"><img src="https://github.com/manuIO/weioImages/blob/master/rotary-encoder-24-pos.jpg" width="400" ></p>

- **Hall sensor SS461R**: A Hall effect sensor is a transducer that varies its output voltage in response to a magnetic field. Hall effect sensors are used for proximity switching, positioning, speed detection, and current sensing applications.  
In its simplest form, the sensor operates as an analog transducer, directly returning a voltage. With a known magnetic field, its distance from the Hall plate can be determined. Using groups of sensors, the relative position of the magnet can be deduced.  
Frequently, a Hall sensor is combined with circuitry that allows the device to act in a digital (on/off) mode, and may be called a switch in this configuration. Commonly seen in industrial applications such as the pictured pneumatic cylinder, they are also used in consumer equipment; for example some computer printers use them to detect missing paper and open covers. When high reliability is required, they are used in keyboards.  
<p align="center"><img src="https://github.com/manuIO/weioImages/blob/master/Hall-sensor-SS461R.jpg" width="400" ></p>


# Actuators

- **Servo motor**: A servomotor is a rotary actuator that allows for precise control of angular position, velocity and acceleration.[1] It consists of a suitable motor coupled to a sensor for position feedback. It also requires a relatively sophisticated controller, often a dedicated module designed specifically for use with servomotors.  
Servomotors are not a specific class of motor although the term servomotor is often used to refer to a motor suitable for use in a closed-loop control system.  
<p align="center"><img src="https://github.com/manuIO/weioImages/blob/master/Servo-Motor.jpg" width="400" ></p>

- **DC motor**: A DC motor is any of a class of electrical machines that converts direct current electrical power into mechanical power. The most common types rely on the forces produced by magnetic fields. Nearly all types of DC motors have some internal mechanism, either electromechanical or electronic, to periodically change the direction of current flow in part of the motor. Most types produce rotary motion; a linear motor directly produces force and motion in a straight line.  
<p align="center"><img src="https://github.com/manuIO/weioImages/blob/master/DCmotor.jpg" width="400" ></p>

- **LEDs (green, yellow, red) 3mm, LEDs (green, yellow, red, blue) 10mm**: A light-emitting diode (LED) is a two-lead semiconductor light source. It is a pn-junction diode, which emits light when activated.[4] When a suitable voltage is applied to the leads, electrons are able to recombine with electron holes within the device, releasing energy in the form of photons. This effect is called electroluminescence, and the color of the light (corresponding to the energy of the photon) is determined by the energy band gap of the semiconductor.  
<p align="center"><img src="https://github.com/manuIO/weioImages/blob/master/LED3mm.jpg" width="400" ></p>

- **RGB LED 5mm**: A light-emitting diode (LED) is a two-lead semiconductor light source. It is a pn-junction diode, which emits light when activated. When a suitable voltage is applied to the leads, electrons are able to recombine with electron holes within the device, releasing energy in the form of photons. This effect is called electroluminescence, and the color of the light (corresponding to the energy of the photon) is determined by the energy band gap of the semiconductor.  
<p align="center"><img src="https://github.com/manuIO/weioImages/blob/master/rgbLED.jpg" width="400" ></p>

- **High power LED strip**: An LED strip consists of a self-adhesive tape and substrate on to which LEDs are placed at regular intervals. Once installed and power applied, the whole length of the strip is illuminated producing a forward light.  
<p align="center"><img src="https://github.com/manuIO/weioImages/blob/master/High-power-LED-strip.jpg" width="400" ></p>

- **Buzzer PB305-RO**: A buzzer or beeper is an audio signaling device,[1] which may be mechanical, electromechanical, or piezoelectric. Typical uses of buzzers and beepers include alarm devices, timers and confirmation of user input such as a mouse click or keystroke.  
<p align="center"><img src="https://github.com/manuIO/weioImages/blob/master/Buzzer-PB305-ROX.jpg" width="400" ></p>

# Components
- **Resistors (150, 1k, 10k, 100k, 1M, 10M)**: Resistors are electronic components which have a specific, never-changing electrical resistance. The resistor’s resistance limits the flow of electrons through a circuit.   
They are passive components, meaning they only consume power (and can’t generate it). Resistors are usually added to circuits where they complement active components like op-amps, microcontrollers, and other integrated circuits. Commonly resistors are used to limit current, divide voltages, and pull-up I/O lines. [Doc](https://learn.sparkfun.com/tutorials/resistors)  
<p align="center"><img src="https://github.com/manuIO/weioImages/blob/master/Resistors.jpg" width="400" ></p>

- **Capacitors (100 pico / 100 nano / 1 & 10 & 100 micro F)**: Capacitors are components that have ability to store energy. They're like a fully charged electric battery. Common applications include local energy storage, voltage spike suppression, and complex signal filtering. [Doc](https://learn.sparkfun.com/tutorials/capacitors)  
<p align="center"><img src="https://github.com/manuIO/weioImages/blob/master/Capacitors.jpg" width="400" ></p>

- **Breadboard**: A breadboard (or protoboard) is a construction base for prototyping of electronics. Because the solderless breadboard does not require soldering, it is reusable. This makes it easy to use for creating temporary prototypes and experimenting with circuit design. For this reason, solderless breadboards are also extremely popular with students and in technological education. [Datasheet](http://www.farnell.com/datasheets/1751665.pdf)  
<p align="center"><img src="https://github.com/manuIO/weioImages/blob/master/Breadboard.jpg" width="400" ></p>

- **Wirings kit**: Male to Male Solderless Flexible Breadboard Jumper Cable Wires.  
<p align="center"><img src="https://github.com/manuIO/weioImages/blob/master/Wiring-Kit.jpg" width="400" ></p>
- **Power transistor TIP102**: Power transistors are devices that have controlled turn on and turn off characteristics. These devices are used a switching devices and are operated in the saturation region resulting in low on state voltage drop. They are turned on when a current signal is given to base or control terminal. The transistor remains on so long as the control signal is present. [Datasheet](http://www.farnell.com/datasheets/1837728.pdf)  
<p align="center"><img src="https://github.com/manuIO/weioImages/blob/master/Power-transistor-TIP102.jpg" width="400" ></p>

- **BJT Transistor 2N2222AG**: A bipolar junction transistor (BJT or bipolar transistor) is a type of transistor that relies on the contact of two types of semiconductor for its operation. BJTs can be used as amplifiers, switches, or in oscillators. BJTs can be found either as individual discrete components, or in large numbers as parts of integrated circuits.  
Bipolar transistors are so named because their operation involves both electrons and holes. These two kinds of charge carriers are characteristic of the two kinds of doped semiconductor material; electrons are majority charge carriers in n-type semiconductors, whereas holes are majority charge carriers in p-type semiconductors. In contrast, unipolar transistors such as the field-effect transistors have only one kind of charge carrier.
<p align="center"><img src="https://github.com/manuIO/weioImages/blob/master/BTJ-Transistor-2N2222AG.jpg" width="400" ></p>

- **Darlington array ULN2803AN**: In electronics, the Darlington transistor (often called a Darlington pair) is a compound structure consisting of two bipolar transistors (either integrated or separated devices) connected in such a way that the current amplified by the first transistor is amplified further by the second one. This configuration gives a much higher common/emitter current gain than each transistor taken separately and, in the case of integrated devices, can take less space than two individual transistors because they can use a shared collector. [Datasheet](http://www.ti.com/lit/ds/symlink/uln2803a.pdf)  
<p align="center"><img src="https://github.com/manuIO/weioImages/blob/master/Darlington-array-ULN2803AN.jpg" width="400" ></p>

- **Serial to parallel M74HC595**: A serial-in/parallel-out shift register is similar to the serial-in/ serial-out shift register in that it shifts data into internal storage elements and shifts data out at the serial-out, data-out, pin. It is different in that it makes all the internal stages available as outputs. Therefore, a serial-in/parallel-out shift register converts data from serial format to parallel format. If four data bits are shifted in by four clock pulses via a single wire at data-in, below, the data becomes available simultaneously on the four Outputs QA to QD after the fourth clock pulse. [Datasheet](http://www.farnell.com/datasheets/1790275.pdf)  
<p align="center"><img src="https://github.com/manuIO/weioImages/blob/master/Serial-to-Parallel-M74HC59581.jpg" width="400" ></p>

- **Op-Amplifier LM358**: An operational amplifier (op-amp) is a DC-coupled high-gain electronic voltage amplifier with a differential input and, usually, a single-ended output.[1] In this configuration, an op-amp produces an output potential (relative to circuit ground) that is typically hundreds of thousands of times larger than the potential difference between its input terminals. [Datasheet](http://www.ti.com/lit/ds/symlink/lm158-n.pdf)  
<p align="center"><img src="https://github.com/manuIO/weioImages/blob/master/Op-Amplifier-LM358.jpg" width="400" ></p>

- **Diode 1N4934**: In electronics, a diode is a two-terminal electronic component with asymmetric conductance; it has low (ideally zero) resistance to current in one direction, and high (ideally infinite) resistance in the other. A semiconductor diode, the most common type today, is a crystalline piece of semiconductor material with a p–n junction connected to two electrical terminals. A vacuum tube diode has two electrodes, a plate (anode) and a heated cathode. 
<p align="center"><img src="https://github.com/manuIO/weioImages/blob/master/Diode-1N4934.jpg" width="400" ></p>

- **H-bridge motor driver L293D**: An H bridge is an electronic circuit that enables a voltage to be applied across a load in either direction. These circuits are often used in robotics and other applications to allow DC motors to run forwards and backwards.  
Most DC-to-AC converters (power inverters), most AC/AC converters, the DC-to-DC push–pull converter, most motor controllers, and many other kinds of power electronics use H bridges. In particular, a bipolar stepper motor is almost invariably driven by a motor controller containing two H bridges. [Datasheet link](http://users.ece.utexas.edu/~valvano/Datasheets/L293d.pdf)  
<p align="center"><img src="https://github.com/manuIO/weioImages/blob/master/H-bridge-driver-L293D.jpg" width="400" ></p>

- **Magnet**: A magnet is a material or object that produces a magnetic field. This magnetic field is invisible but is responsible for the most notable property of a magnet: a force that pulls on other ferromagnetic materials, such as iron, and attracts or repels other magnets.  
<p align="center"><img src="https://github.com/manuIO/weioImages/blob/master/Magnet.jpg" width="400" ></p>