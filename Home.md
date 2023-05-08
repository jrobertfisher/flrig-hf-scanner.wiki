# Welcome to the flrig-hf-scanner wiki!

## Demo
<iframe width="560" height="315" src="https://www.youtube.com/embed/N-Tmk0ro_xg" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

## Setup

On the initial launch, FLRig HF Scanner needs to be connected to a FLRig Server. Enter the hostname/IP address and port number, then press **Connect**.

![image](https://user-images.githubusercontent.com/21964794/236855210-f1b25f05-4f25-4410-8204-40cea93dbfc6.png)

Check the FLRig configuration for the correct port number (e.g., 12345 by default).

![image](https://user-images.githubusercontent.com/21964794/236855560-447ea6bc-9fcf-40c0-9220-ed7c9678405a.png)

When a successful connection is made, the version of the FLRig server will be displayed at the top next to **Status**.

![image](https://user-images.githubusercontent.com/21964794/236855641-6e9cbec4-6f05-4033-82b7-3d6c09a2bb87.png)

## Operations

Once a connection is established, select the band you wish to scan using the Bands buttons.

![image](https://user-images.githubusercontent.com/21964794/236858518-b5b26386-d1d1-4a7a-9d2c-9db7a887ca28.png)

The band buttons will change the frequency on the radio and FLrig. Ensure FLrig is configured correctly and able to change the transceiver frequencies.

![image](https://user-images.githubusercontent.com/21964794/236855867-5cf03b7f-1cfe-4b1a-b5a1-31b3fdc9c48d.png)

**Notice**: Changing the bands will also change the mode from lower side-band (LSB) to upper side-band (USB) for the frequency.

![image](https://user-images.githubusercontent.com/21964794/236855970-c26d0295-8e8c-4a69-ae24-aa59b2abfa52.png)

Use the dB Sensitivity slider to tune when the scanner stops on detected conversations. Lower numbers will increase sensitivity (scans will stop often), and higher numbers will decrease sensitivity (scans will stop less often).

Step Size will change the number of Hz the scan will use to step forward. 500 Hz will scan faster but could miss conversations.

During a scan, the current Signal dB is displayed. When a scan detects a signal, it shows the dB that triggered the scan to stop.

![image](https://user-images.githubusercontent.com/21964794/236856212-25021460-f6c9-4f9e-8326-6435066e3b95.png)