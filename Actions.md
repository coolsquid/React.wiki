## Actions
Parameters are provided after the action name.
- send_chat requires message (string, the message you want to send)
- feed requires amount (number, in half food points)
- kill
- damage requires amount (number, in half hearts)
- heal requires amount (number, in half hearts)
- set_time requires time (day/night)
- change_weather requires nothing, but you should provide either rain (true/false) or thunder (true/false)
- burn requires duration (in seconds)
- extinguish
- add_potion_effect requires potion (string, "minecraft:strength"), optionally amplifier and duration (numbers)
- remove_potion_effect requires potion (string, "minecraft:strength")
- set_invulnerable requires invulnerable (true/false)
- set_position requires x, y, z (numbers, can be relative to the current position by using ~)
- cancel
- log requires message (string, whatever you want to log)
