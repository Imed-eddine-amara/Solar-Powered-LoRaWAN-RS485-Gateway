# Solar-Powered-LoRaWAN-RS485-Gateway
Remote industrial/agricultural sensing over a  RS485 bus with long-range LoRaWAN backhaul. Ultra-low-power "Deep Sleep" architecture with solar energy harvesting and high-efficiency boost voltage generation.

1. Core Processing & Connectivity

MCU/Radio: RAK3172 (STM32WLE5CC). This serves as the system brain, handling the LoRaWAN stack and local logic. Chosen for its integrated RF front-end and extreme low-power sleep modes.

External Storage: S25FL064L NOR Flash (64Mbit). Connected via SPI. Used for local data logging of RS485 sensor readings to prevent data loss during network outages.

Update: Pull-up resistors added to CS#, WP#, and HOLD# for bus stability during MCU boot/sleep.

2. Power Management Tree

Solar Charging: BQ24074 Power-Path Manager. Manages input from a solar panel to charge a 3.7V Li-ion battery while simultaneously powering the system.

Configuration: EN1/EN2 set for ILIM-based current limiting; SYSOFF grounded for permanent battery connection.

Main Logic Rail: SGM6036-3.3 (3.3V, 600mA). Provides  power to the RAK3172, NOR Flash, and RS485 transceiver.

Update: Port types set to Unspecified to resolve Power/Input conflicts; EN tied to BAT_IN for always-on operation.

Sensor Power (High Voltage): TLV61046A Boost Converter. Steps up battery voltage to  	 to power remote RS485 sensors.

Refinement: Uses high-capacitance 1210 package output capacitors to mitigate DC bias effects.

3. Industrial RS485 Interface

Transceiver: THVD2419DR. A fault-protected RS485 transceiver with $\pm 70V$ bus protection and $\pm 15V$ common-mode range.

Update: DE (Driver Enable) and REn (Receiver Enable) are controlled by independent GPIOs to allow the chip to enter its 50nA Deep Sleep mode.

Protection: SM712 TVS Diode Array. Specifically designed for RS485, shunting asymmetrical surges (lightning/ESD) on the A/B lines to ground.

Stability: $120\Omega$ termination resistor and $10k\Omega$ failsafe biasing resistors added to the A/B differential pair.

4. Hardware Specifications & Footprints

Passive Sizing:

0603: Used for logic, signal pull-ups, and RF matching to minimize parasitic inductance and save space.

0805/1206: Used for the 12V boost path and 3.3V power rails to ensure voltage rating safety and mechanical reliability during thermal cycling.

PCB Strategy: 4-layer stackup (Signal-GND-VCC-Signal) to maintain a solid $50\Omega$ RF path for LoRa and a $120\Omega$ differential pair for RS485.

5. System Logic Flow

Sleep: RAK3172, NOR Flash, and THVD2419 enter Deep Sleep ($\mu A$ total draw).

Wake: RAK3172 wakes via internal RTC.

Sensor Power: Boost converter enabled to provide 12V to remote sensors.

Data Acquisition: THVD2419 enabled; RAK3172 queries sensors via Modbus/RS485 and logs data to S25FL NOR Flash.

Transmission: LoRaWAN packet is formatted and sent to the gateway.

Cycle Repeats: Boost and Transceiver are disabled; system returns to sleep.
