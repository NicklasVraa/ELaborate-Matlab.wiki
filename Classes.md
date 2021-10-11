### **`Circuit`**
The class modelling a circuit. The circuit-object contains the circuit's properties, like arrays of circuit elements, arranged by type.
- `get_netlist()` \
  Returns string representation of the circuit-object.

- `status()` \
  Prints the status of the circuit object.


### **`ELAB`**
This class inherits all functionality from the classes `Analyzer`, `Transmuter` and `Visualizer`, which all contain exclusively static methods and each having only the methods, which fit under their respective names. 'ELAB' and 'Circuit' are the *only* classes, the user have to deal with.

---

#### **`Transmuter`**
A collection of functions, specifically for safely altering the circuit object or even converting the circuit to another form.
- `simplify()` \
  Combines parallel and series elements, adds them to the circuit object, then removes the old elements, thereby reducing the number of elements comprising the circuit.

- `model()` \
  Replaces a given transistor with a corresponding sub-circuit, modelling the behavior of the transistor, thereby making it possible to do linear analysis.

---

#### **`Analyzer`**
A collection of functions designed to facilitate symbolic and numerical analysis of a given circuit object.
- `analyze(circuit, signal_type)` \
  Defines a system of equations, which describes the circuit, using *Modified Nodal Analysis*. The result of solving the system, is a list of node voltages and source currents. Once run, this function updates the given `circuit` object with the discovered information. The `signal_type` is either 'AC' or 'DC'.

- `numerical()` \
  Evaluates the circuit numerically, *if* the circuit has been symbolically analyzed, and *if* any numerical element information was given in the netlist file, when the circuit object was constructed. The numerical evaluation will be partial, if any information is missing.

- `transfer(input, output, numerical)` \
  Returns the transfer function, that describes the AC-response of the circuit, at different frequencies. The boolean value `numerical`, decides if the transfer function is found as symbolic or numerical. Only the numerical transfer function can be plotted.

---

#### **`Visualizer`**
A collection of visualization- and graphing-functionality, specifically designed to further the user's understanding of a given circuit object.
- `response()` \
  Plots circuit step-response, if the numerical transfer function has been found, and saves graph-data to the circuit object.

- `zero_pole()` \
  Returns the zeros and poles of the circuit transfer function, along with a printable zero-pole-plot, if the numerical transfer function has been found. It also saves graph-data to the circuit object.

- `bode()` \
  Bode-plots the circuit transfer function, showing amplitude-frequency- and phase-frequency-relationships, if the numerical transfer function has been found. It also saves graph-data to the circuit object.

- `nyquist()` \
  Nyquist-plots the circuit transfer function, if the numerical transfer function has been found. It also saves graph-data to the circuit object.