One of the most popular issues many newcomers encounter is the problem when filament doesn't stick to the bed, although [bed leveling](https://github.com/navaismo/Ender-3V3-SE/wiki/Bed-Leveling) seem to be fine, or when printed part is get knocked off the bed mid print.

**TL;DR: calibrate Z-offset, keep your bed clean, use different infill patterns**

# Main causes of bed adhesion issues

## Wrong Z-offset

To make filament stick to the bed the nozzle must be at optimal height above the bed. The [auto Z-offset calibration](https://github.com/navaismo/Ender-3V3-SE/wiki/Z%E2%80%90Offset) is not very precise and thus requires manual calibration.

**Solution: manualy calibrate Z-offset**

## Dirty bed

Human skin is always covered with dirt, sweat and grease, especially on fingertips. Once they touch the bed surface it leaves greasy, but invisible stains on surface which prevent filament from sticking to bed.

**Solution: wash the bed with dish soap (or regular soap without skin softening oils) in warm water, wash your hands, put the dry bed sheet onto bed gantry _without touching the surface with fingers_.**

## Parts are knocked off midprint

Loose adhesion might work to some extent, but once it's time to print rectilinear infill which crosses itself on the same layer, it bumps into those lines and might knock off the printed part (especially so with bad adhesion).

Solution: prefer different infill types (lightning, gyroid, cubic subdivision, etc.)
