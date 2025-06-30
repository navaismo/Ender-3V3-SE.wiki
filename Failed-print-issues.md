Apart from the [bed adhesion issues](https://github.com/navaismo/Ender-3V3-SE/wiki/Bed-adhesion-issues) there're many ways your prints could fail later in the print process. Here are some most popular issues and their possible solutions.

# Print failures

## Failed support structure

Sometimes support structures get knocked off or delaminate from the print bed.

_The reason:_
_ - support structure is too sparse and had little sideways connections_
 _- support structure had too small bed contact area_
 _- bed surface might have been dirty under support structure_

**Solution:**
 - **[clean up the bed](https://github.com/navaismo/Ender-3V3-SE/wiki/Bed-adhesion-issues)**
 - **use interconnected support structures in your slicer**
 - **use different support type (regular vs tree-like)**
 - **set minimum support structure width (for tree-like supports)**

## Big blob of death

You decided to leave your printer for an hour or two and returned to IT. The huge blob of molten filament bulging from the hotend. It looks horrible and it is not very easy to fix.

_The reason: your hotend was not tightened enough and molten filament leaked through threads between heatbreak and heatblock or heatblock and nozzle._

**Solution: First, remove the plastic cover from the print head, held by side screws. Use a heat gun to soften the blob of filament and carefully pull the filament away using pliers. You may want to heat up your nozzle so that it comes off of it easier, but keep an eye on it and temperature readings: the wires might have lost their insulation and could be shorting, which is pretty dangerous.**

**Bit by bit, clean up the mess. Replace all the damaged parts. Make sure to properly install and tighten up all the threaded parts of hotend**

