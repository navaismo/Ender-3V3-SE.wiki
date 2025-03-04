## Z-Offset meaning and calibration

Z-offset stands for the vertical distance between the triggering point of bed leveling sensor and the actual nozzle tip. It's obvious that when extended the CRTouch sensor tip is below the nozzle (otherwise the nozzle would collide with print bed first). Z-Offset defines how much the nozzle needs to move down to meet the point where bed leveling sensor was triggered.

![Z-Offset in the overall scheme of extruder assembly](https://github.com/user-attachments/assets/dc9b07e7-a2fd-41ec-9908-643d287c3b13)

## One Z-Offset to fit everyone

Every machine is different and there are slight differences in hotend assembly which make Z-Offset unique to one's current setup. Single Z-Offset will not work for different machines. Single Z-Offset will have to be calibrated if any of part of the hotend or CRTouch mounting are fiddled with. This means, changing nozzle requires Z-Offset calibration. Upgrading to ceramic block needs Z-Offset calibration. Removing and re-attaching the CRTouch or it's bracket needs Z-Offset calibration.

**Good news is, until you mess with hotend assembly, your calibrated Z-Offset will stay the same and can be manually restored to it's known good value.**

## Calibrating Z-Offset

Your [bed leveling might be spot on](Bed-Leveling), but if your Z-Offset is wrong you'll be printing either too high, resulting in filament not sticking to the bed, or too low, resulting in filament being too squished into the bed surface and thus being dragged by the nozzle and being scraped off the bed surface.

The auto level function will try to determine this, which relies on the tension sensor under the front left bed corner to estimate the triggering point of when the nozzle touches the bed. This isn't very reliable way to measure it, thus **automatic Z-Offset is usually not very good**.

Decrease the value to lower the nozzle towards the bed. Do not lower it too much or it will start dragging the nozzle. Increase the value to lift the nozzle.