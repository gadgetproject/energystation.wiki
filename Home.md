# Energy Station

* Counts 1Wh LED pulses to give electricity meter feature
* Measures time between pulses to give instantaneous power
* Collates power over time
  * Store average power in 3s slots -> 30 slots per 90s
  * Store average power in 90s slots -> 30 slots per 45m
  * Store average power in 45m slots -> 32 slots per day
  * Store average power in 24h slots
<br>

* BLE GATT service, encrypted
* Enable bonding for 30s with button short press
* Clear all bonds with long button press
<br>

* LiPo powered
* USBC charge
* 12 month battery capacity disconnected
