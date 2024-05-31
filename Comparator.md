<img src="https://github.com/scanner-darkly/eightfold-docs/blob/main/images/comparator_panel.jpg?raw=true" alt="comparator panel" width="74" height="380" />

A polyphonic comparator - generate a gate when the input voltage reaches the corresponding threshold level. 

There are 8 levels which are controlled by knobs (with the range of -10V..+10V). Whenever the input voltage reaches a level, the corresponding gate will go high (and the corresponding LED will be on). Please note that the condition is that the input voltage must _reach_ the level, not _exceed_ it - this is why all the LEDs will be on when you add a new instance (all knobs are set to 0 by default, and with nothing patched the input voltage is 0). This makes it easier to control when you want the gates to go high.

The `DOT` mode changes the behaviour so that only the gate for the highest reached level is on. This is useful if you only want one gate to be active at any given time.

The polyphonic `LEVELS` input can be used to control levels - 8 voltages applied here will be added to the knob values. [Formation module](https://github.com/scanner-darkly/eightfold/wiki/Formation) is great for controlling levels, since you can easily create 8 spread voltages instead of setting individual knobs:

<img src="https://github.com/scanner-darkly/eightfold-docs/blob/main/images/formation_comparator_transgate.jpg?raw=true" alt="formation patched to comparator's levels input" width="210" height="379" />

You can use [Lines](https://github.com/scanner-darkly/eightfold/wiki/Lines) to easily visualize the levels.

Plug an LFO into the input and use Comparator to generate 8 gates - and you can change the timing feel by either changing the LFO waveform or by changing the levels. This makes Comparator a great companion for [Transgate](https://github.com/scanner-darkly/eightfold/wiki/Transgate):

<img src="https://github.com/scanner-darkly/eightfold-docs/blob/main/images/comparator_transgate.jpg?raw=true" alt="formation patched to comparator's levels input" width="149" height="380" />
