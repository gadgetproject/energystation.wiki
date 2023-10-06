# Energy Station

* Counts 1Wh LED pulses to give electricity meter feature
* Measures time between pulses to give instantaneous power
* Collates power over time
  * Store average power in 3s slots -> 30 slots per 90s
  * Store average power in 90s slots -> 30 slots per 45m
  * Store average power in 45m slots -> 32 slots per 24h
  * Store average power in 24h slots
  * Rotate sub-24h data with "set time" function to align with midnight
<br>

* BLE GATT service, encrypted
* Enable bonding for 30s with button short press
* Clear all bonds with long button press
<br>

* LiPo powered
* USBC charge
* 12 month battery capacity disconnected
