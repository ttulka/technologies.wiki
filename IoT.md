## LoRa and LoRaWAN

**LoRa** = Wireless modulation technology on the physical layer developed by Semtech

**LoRaWAN** = Communication protocol on the LoRa phy. (analog to the IP layer)

![LoRa: bandwidth vs range](https://raw.githubusercontent.com/ttulka/technologies/master/assets/lora-bandwidth-vs-range.png)

Limits
- Bandwidth 250 bits per sec (low bandwidth => low energy)
- Only 1 % of the bandwidth is allowed to be used by a single device => max bandwidth per device is 2.5 bps
- Link budget in EU is ca 150 dB at 800 km (free space)

![LoRa demodulation](https://raw.githubusercontent.com/ttulka/technologies/master/assets/lora-demodulation.png)

### LoRaWAN

- Open source protocol developed by the LoRa Alliance
- Aims to securely connect LoRa devices to the internet
- Classes of LoRaWAN devices: A, B, C (*downlink* - message from the network, *uplink* - message from the device)
  - **A**: low power consumption, sleeping most of the time, can receive a downlink only as a response to an uplink just sent - only the end-device can initiate communication. Fire alarms, flood detectors.
  - **B**: average battery life, listen to the network *periodically* to receive a downlink and also after sending an uplink. Metering temperature etc.
  - **C**: high power consumption, *continuously* listening to the network downlinks (no latency) except when sending uplinks. Traffic monitoring and near-real-time apps.


