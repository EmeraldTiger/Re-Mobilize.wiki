Mappers can now specify a speed and lip just like regular doors.

A new **state** property tracks the opening state of the door:

0. Closed (default)
1. Half way (when the first move has completed)
2. Open (when the second move has completed)
3. Half way back (when the door has returned half way during its closing sequence)

This allows to trigger events when the secret door is in a certain state thanks to trigger_filter.
