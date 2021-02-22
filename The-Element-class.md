### **`Element`**
This is the base class for all circuit elements. It's the class on top of which, all other circuit elements classes, are built. Whatever the element class contains, is inherited by specific circuit elements classes. The user does not ever have to deal with the 'Element' class or any of its subclasses, if you construct circuits through the 'Circuit' class.

It contains only abstract functions and basic properties. It inherits from 'handle' and 'mixin.heterogeneous', which makes it possible for subclasses to share array structures.

- `Indep_S` \
  Basis for all independent sources: `Indep_VS` and `Indep_IS`.

- `Passive` \
  Basis for all passive elements: `Resistor`, `Inductor` and `Capacitor`.

- `Dep_S` \
  Basis for all dependent/controlled sources: `VCVS`, `VCCS`, `CCVS`, and `CCCS`.

- `Transistor` \
  Basis for all transistor variations: `BJT` and `MOSFET`.

- `Amplifier` \
  Basis for all amplifier elements: `Ideal_OpAmp`.