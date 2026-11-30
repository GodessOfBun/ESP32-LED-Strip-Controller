## Introduction: 
<img width="50%" height="50%" alt="3Dview" src="https://github.com/user-attachments/assets/b3b9bc19-9fc0-4589-b4b3-9fab25d44590" />


This ESP32-C6 Based board is designed to control up to 5 channels of an LED Strip. Each channel is in theory capable of 4A up to 24V with the total current drawn from the board not exceeding 5A. Although in theory there isn't much preventing it from reaching higher currents other than barrel jack connector, trace width and the bulk capacitor and so on.
MOSFET remains below 50c with a 99% duty cycle at 2.4A/24v @ 25KHz in testing. In theory, according to my calculations, it can easily handle 4A or even 4.5A/5A. above 4A is not recommended. The firmware is compatible with Matter (using the code I'm too eepy and busy to upload right now) and HA with ESPHome.
Measured Channel FET rise time: 12.5ns.

Soft-start can be skipped using  R25. C28 can safely be ignored in most cases. R21 can be  added  to slow the switching of the 3.3v rail to improve EMI. C22 and R22 can be used  to further reduce high frequency noise if needed. C14 can be safely skipped but can be  used to increase the transient performance of the  board. Improper values will cause ringing oscilation and poor loop control and stability.

The board is designed for 25KHz in mind but can be used with a lower or higher frequency within reason.

You can leave unused channnels empty and not solder them to save on cost. 

Change the fuse according to your needs.

Note: It features a 0201 test LED originally used as a fun challenge for soldering, you can ignore it.

A IPEX connector is used to debug and monitor the 3.3v rail ripple and transient performance. Note however that the 50 ohm termination seems to not be working, I will confirm why when the project is finished as it's not essential and works perfectly fine with a probe tip to BNC adapter as the probe is designed to be purposely lossy and cancel ringing. A BNC to IPEX Cable is recommended. Note that IPEX connectors are not meant for frequent unplugging and replugging. The socket is rated for 30-50 mating cycles

### Notes:
Frequency of 2.2MHz was chosen for the 3.3v rail to improve transient response and performance/size of the buck converter. Efficiency is not a big concern for such an application.

## Potential  Improvemtns:
- [ ] Add a factory reset button seperate from BOOT.
- [x] External antenna instead of built-in PCB
- [x] Switch from ESP32-C2 to C6 or similiar for better matter compatbility and performance.
- [ ] Use a dedicated ESP32 IC instead of a pre-made module as the PCB is already 4 layers hence the impedance matching is very easy and does not add additional cost. (1CAD-1.5CAD estimated savings at low quantities, not worth the trouble atm. It will also need 0201 components)
- [x] Add a polymer/tantalum bulk cap for esp32 to reduce wifi transmission transients.
- [ ] Consider pushign the boost capacitor in beteen inductor to reduce loop area, high current area will increase, but overall current area will reduce (I have no idea which one is better)
- [ ] Calculate and confirm feed-forward capacitor for the 3.3v rail. (It is picked based on gut feeling)
- [ ] Improve hand-solderability, use bigger TVS diodes.
- [ ] Add jumper for 3.3v from programming header.
- [ ] (?) Debug LED for each channel
- [X] (?) RGB Indicator LED for when WiFI is connected and device is commisioned. (not RGB but oh well, there's only so much space on this tiny board and I'm tired.)
- [ ] (?) Software based SSFM solution for each channel to reduce EMI emitted from the LED Strips as they are difficult to shield and user assembled. For a simpler but less effective solution, Each channel can operate at a slightly different ferquency.
