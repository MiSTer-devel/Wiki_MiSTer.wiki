## What is the problem?
Many old computers have analog parts, for example audio boards that have partly analog synthesis and old desktop computers with tape input.

Until [MiSTer Discrete](https://github.com/jopdorp/MiSTer-Discrete) is more mature, there is no convenient way to directly simulate electronic circuits in real time on the MiSTer.
So to implement these type of circuits in fpga, you will have to come up with some kind of simulation of the behavior of the electronic circuits.

The [Arcade-Battlezone](https://github.com/jopdorp/Arcade-BattleZone_MiSTer) core is an example of a core with analog sound synthesis.

## MiSTer Discrete

This is now the preferred way of implementing analog simulations.

The [MiSTer Discrete](https://github.com/jopdorp/MiSTer-Discrete) project is a standardized collection of subcircuits that can we wired together to create an in-core analog circuit simulation.

It follows a discipline described in the [project readme](https://github.com/jopdorp/MiSTer-Discrete). The methodology is similar to the one described below, but the modules are smaller subcircuits that are compatible with other modules from the MiSTer Discrete family of analog modeling chips.
By wiring them together you can create full simulated analog circuits.

## Traditional analog sound modeling:

1. Find youtube video's of people playing the actual game, to get some idea of the sounds it has.
1. Play the game in an emulator, paying extra attention to sounds that do not sound the same in the emulator as in the video of the actual machine
1. Identify the digital and analog parts of the schematic.

   One thing to keep in mind is that the digital parts run at the system clock speed, or sometimes a separate clock source that is closer to the audible frequency spectrum, in Arcade Battlezone there is a 12khz input to a digital noise circuit, of which the output goes into and analog integrator circuit. This creates an axplosion sound. The implementation of this sound is listed at "inverting amplifier" below.
   
   The analog parts will be outputting at audio sample rate, i.e. 48khz
1. Implement all the digital parts, common digital components in sound systems are:
   * linear feedback shift register:

     ![linear feedback shift register](https://user-images.githubusercontent.com/727070/160256936-d506f6cd-c655-470e-8221-d5c4e5e955c8.png)
     
     An implementation of a similar circuit in arcade battlezone can be found [here](https://github.com/jopdorp/Arcade-BattleZone_MiSTer/blob/sound/rtl/noise_shifters.sv):

   * flipflops, like the jk flipflop, implemented [here](https://github.com/jopdorp/Arcade-BattleZone_MiSTer/blob/sound/rtl/jk74109.sv):

1. Identify analog circuits with isolated behavior, i.e. 1 input, 1 output. These can be individually implemented and tested.
1. Identify common, easily recognisable and implementable parts, such as: 
   *  [low pass filters](https://www.electronics-tutorials.ws/filter/filter_2.html)

      ![low pass](https://user-images.githubusercontent.com/16388068/159795426-ab956131-50dc-4b8c-b04e-aa196a921b15.png)

      This can be implemented using an iir low pass filter, you can find the parameters using [this spreadsheet](https://docs.google.com/spreadsheets/d/1Z2DNhAQyqkDpNVJuzYPk3ZeW4rChxN7fTKsLGvb2r7g/edit#gid=0)
      
      Some implementations of iir filters:

      * https://github.com/MiSTer-devel/Arcade-Blockade_MiSTer/blob/main/rtl/audio/blockade_lpf.v
      * https://github.com/MiSTer-devel/Arcade-Blockade_MiSTer/blob/main/rtl/audio/iir_1st_order.v
      
      A simpler type:

      * https://github.com/jopdorp/Arcade-BattleZone_MiSTer/blob/sound/rtl/iir.sv
   
   * [high pass filters](https://www.electronics-tutorials.ws/filter/filter_3.html)

      ![high pass filter](https://user-images.githubusercontent.com/16388068/159795576-687173fe-48f2-4d6f-9d99-4427cb6990a9.png)

   * inverting amplifiers

      ![inverting amplifier](https://user-images.githubusercontent.com/16388068/159795639-017bde02-e853-46ef-9dc0-e620b08cca7a.png)

     This is essentially a sign inversion of the sample, followed by a (fixed sign) multiplication.

   * non inverting amplifiers

      ![non inverting amplifier](https://user-images.githubusercontent.com/16388068/159795687-ebcb695c-57e9-478d-832b-76ba4770f319.png)

     This is just a (fixed sign) multiplication of the sample

   * differential amplifiers

      ![differential amplifier](https://user-images.githubusercontent.com/16388068/159795727-654429fb-223d-4d0c-b81f-97e2dfd39ff5.png)

   * inverting integrators

      ![inverting integrator](https://user-images.githubusercontent.com/16388068/159795786-2c7e3908-bf68-49d8-bfa3-162923e3e858.png)

     or

      ![inverting integrator](https://user-images.githubusercontent.com/16388068/159795819-66f798bf-d787-40f0-bbbb-0f35170ef8c3.png)

     This is essentially a sign inversion of the sample, followed by a multiplication, with the result being stored in a reg.

     The multiplication is run repeatedly, each audio clock cycle, Resulting in a "release/decay" type amplifier envelope.
     
     An example of an implementation of this can be found [here](https://github.com/jopdorp/Arcade-BattleZone_MiSTer/blob/6606cbce7760c60fc06e613292f731f76ffb18ba/rtl/noise_sound.sv#L52) 

   * other common [opamp circuits](https://en.wikipedia.org/wiki/Operational_amplifier_applications)
   * [additive mixers](https://en.wikipedia.org/wiki/Electronic_mixer)

     ![additive mixer](https://upload.wikimedia.org/wikipedia/en/thumb/5/5a/Passive_Mixer.jpg/250px-Passive_Mixer.jpg)

     An additive mixer just adds up/averages two signals. If the resistance is higher for one signal than the other, this will result in a volume difference between them.

1. All the parts that are going to need more attention, make note of what these parts are an try to guess what they are for. [Differentiators](https://en.wikipedia.org/wiki/Operational_amplifier_applications#Inverting_differentiator) and [integrators](https://en.wikipedia.org/wiki/Operational_amplifier_applications#Inverting_integrator) combined with [555 timers](https://www.electronics-tutorials.ws/waveforms/555_oscillator.html)  and noise inputs can be tricky.
1. Implement the mixers
1. Implement the filters
1. Implement the difficult parts of the circuit:
   1. Implement the circuit in a simlator.
   1. Figure out what input goes into the circuit when the game gets played.
   1. Run the simulation with the correct input and save the output as a wav file
   1. Analyse the output by looking at it in a wave editor like audacity and listening to it.
   1. Is the input always the same? (not noise as input) Does the circuit always response in the same way? (not generating noise)
      1. Sample the output of the simulation
      1. Convert the sample into an array literal and trigger it as needed, usually the sample will just be triggered by a pulse in this case.
   1. If the analog circuit has noise as input or has variable inputs such as a number controlled frequency or speed you will need to:
      1. make a mathematical model of the analog circuit.
      1. implement the model in an easy to use programming language such as python
      1. compare the output of the mathematical model with the output of the circuit simulation using the same inputs. They have to be close, but not identical, but they should be identical to the hearing.
      1. rework your mathematical model to not have to use any dividers in real time, this is done in two steps 
         1. by algebra
         1. by precalculating any left-over divisions into division lookup-tables
      1. you can also create other kind of lookup tables, for example a sine wave.
      1. implement the mathematical model in HDL
    1. verify the outputs of the HDL with a tesbench
    1. hook up the chip to the rest of our core!


## Handy links:
### Developer journeys of analog circuit implementations
[MiSTer - Head On](https://github.com/MiSTer-devel/Wiki_MiSTer/wiki/Developer-journey:-Implementing-the-Head-On-sound-PCB)
### Informational resources
* For finding the right values of a filter: https://www.micromodeler.com/dsp/
* Common operational amplifier uses, such as differentiators and integrators: https://en.wikipedia.org/wiki/Operational_amplifier_applications
* Explanation of how 555 timers work: https://www.electronics-tutorials.ws/waveforms/555_oscillator.html
* Spice programming https://www.allaboutcircuits.com/textbook/reference/chpt-7/fundamentals-spice-programming/

### Code examples
* example of a noise-based sound python implementation in a notebook:
https://github.com/jopdorp/Arcade-BattleZone_MiSTer/blob/sound/spice/Red%20baron%20crash%20circuit%20sim.ipynb
* example of a piece of python code that generates a lookup table:
https://github.com/jopdorp/Arcade-BattleZone_MiSTer/blob/sound/rtl/generate_control_coltages_to_frequency.py
* example of a common digital noise generator:
https://github.com/jopdorp/Arcade-BattleZone_MiSTer/blob/sound/rtl/noise_source_shell_explo.sv
* example of a sine-based sound that takes noise as input:
https://github.com/jopdorp/Arcade-BattleZone_MiSTer/blob/sound/rtl/bang_sound.sv
* example of a script that can take the output of a spice simulation and generate a wav file from it:
https://github.com/jopdorp/Arcade-BattleZone_MiSTer/blob/sound/spice/spicetowav.py
* example of a spice netlist for a noise based sound:
https://github.com/jopdorp/Arcade-BattleZone_MiSTer/blob/sound/spice/bang.cir

### Tooling
* https://www.falstad.com/circuit/
* http://ngspice.sourceforge.net/
* https://www.audacityteam.org/