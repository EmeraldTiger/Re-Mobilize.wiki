This trigger acts like a trigger_relay triggering its target after a delay. Unlike trigger_relay, the delay is not known in advance. That's a random delay instead, between the minimum .delay and the maximum .wait values.
When equiped with a targetname and fired, it toggles on/off.
If the 'Once' spawnflag is set, the activation of the trigger's targets occurs just once then the trigger automatically switches itself off.
Otherwise (default), the targets are continuously fired randomly, again and again.