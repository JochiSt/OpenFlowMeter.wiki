In general the methods used in this flowmeter are quite similar to hot wire anemometers. Many of the methods should be able to be adapted as well. 

But why a different design?

The reason is space and availability. For a hot wire anemometer, you need a wire with a certain length. This needs to be assembled and mounted into your gas flow. 

A temperature sensor - from stock - has a small footprint and good commercial availability. By this, gas flows in small pipes can be measured.

The uncertainty of the flow measurement depends on the speed of the gas around the sensor. If a low flow should be measured, decreasing the pipe diameter increases the speed of the gas. On the other hand, the pressure drop is increased.

# Function
The flow is measured via the amount of heat "removed" from a heated temperature sensor. Because a linear behaviour is important, a PT100 has been chosen. These PT100 are available in small packages - either SMD or on a small ceramic substrate with wires attached.

For normal currents at the order of 1mA are used to readout the resistance of the PT100 by measuring the voltage across the resistor. If we use a a higher current, the temperature sensor gets heated and measures a higher temperature than ambient. If there is a air flow over the sensor element, it gets cooled. 

There are different methods how the amount of cooling - which is proportional to the air speed - can be determined. In the following everything is related to air. Of course, all principles should work with other gases as well. There is "just" some conversion based on the thermal properties needed.

## Pulsed Current
For a constant air flow, it is possible to pulse the current. For the slope of the temperature rise, the stable temperature as well as from the slope of the falling temperature, the gas flow can been determined.

In detail, the measurement cycle looks for example like:
1. measure at 1mA
1. increase the current to 20mA
1. measure the temperature until a stable level can be observed
1. decrease the current to 1mA again
1. wait until everything is stable again
1. repeat from 1.

## Continuous High Temperature
If the airflow changes rapidly, this can hardly been measured with the method above. Instead the PT100 can be kept at a constant high temperature, which requires a "high" current. If the airflow increases, the cooling increases and a higher current is needed to compensate for this. By this the current is somehow a measure for the air flow.

The disadvantage of this method is, that we cannot get any information about the ambient temperature. This results in choosing a temperature, which cannot been reached by ambient temperature. Furthermore this method requires a solid regulation algorithm, which is fast enough to compensate the changes in temperature by heating more or less.