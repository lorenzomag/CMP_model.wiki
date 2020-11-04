This project bases the generation and simulation of events on particles and interactions described in the UFO (Universal FeynRules Output) file provided.

A UFO includes all particle and interactions parameters, such as mass, charge, yukawa coupling constans, _etc_. This will be modified along the way to tweak such parameters and test different models.

For detailed info on UFOs, check the [documentation](https://arxiv.org/abs/1108.2040).

# Project UFO
The UFO used in this project is [in this directory](../tree/master/gen/Base/DM)

# Newly introduced particles
Names of particles and antiparticles in the UFO:

- __Charged fermionic companion particle Chi+:__ ```~chi+``` and ```~chi-```
- __Charged bosonic particle S+:__ ```phi+``` and ```phi-``` (s is already taken by strange quark)
- __Leptonic heavy neutrinos N1, N2, and N3:__ ```NN1```, ```NN2```, and ```NN3```
- __Dark matter candidate Psi:__ ```~psi``` and ```~psi~```

![New particles](table.png)

The parameters of each partile are grouped in the particle.py and can be modified in parameters.py.

## Interaction parameters

![Interactions](vertices.png)

Names of parameters in the UFO:
- __y1:__ ```yl1```
- __y2:__ ```y2e```, ```y2m```, and ```y2t``` for electron, muon, and tau heavy neutrinos respectively.

These can be modified in the parameters.py file in [in this directory](../tree/master/gen/Base/DM)