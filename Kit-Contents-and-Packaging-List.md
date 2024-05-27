# Kit Contents and Packaging List

## The Back Side of FAE Kit Robot

![image](https://github.com/Babu-Manoj/Sample/blob/main/Images/Picture1.png?raw=true)

As shown in the image:

1. **Power On/Off Switch**: For turning on and off the FAE Kit.
2. **OLED**: Mounted on the back side of the AMR. It displays various parameters such as host ID and password, QR code for connection with AMR, battery level, board temperature, etc.
3. **Wi-Fi Antennas (3a & 3b)**: Connected to the back side of the AMR. The antennas are directly connected to the NVIDIA® Jetson Orin™ Nano Wi-Fi module using SMA to ULF connector.
4. **RJ45 Connector**: For connecting NVIDIA Orin with any network.
5. **Type C Connector**: Located at the backside of AMR to directly access the Type C port of the NVIDIA Orin.
6. **Estop Switch**: Used in emergency conditions where the user wants to stop the AMR.
7. **24V DC Input Connector**: To power the AMR directly from a 24V DC adaptor. When a DC adaptor is inserted, the battery supply will automatically get disconnected, and the AMR will be powered by the DC supply.
   - Recommended 24V adaptor: [Phihong PPL300U-240](https://www.phihong.com/products/adapters/ppl300u-240/)
8. **Panel Mount XT60 Male Connector**: Used for charging the robot battery. Please refer to the battery charging instructions to charge the battery.

## Taking Out the AMR from the Case

1. Open the case and take out the robot from the box.
   - ![Insert Image](#)
2. Take out the ToF from the bottom compartment of the case.
   - ![Insert Image](#)

Once it is connected, we can start Foxglove. If the master is showing down or SSID is not visible on your PC, please see our troubleshooting page.
```

