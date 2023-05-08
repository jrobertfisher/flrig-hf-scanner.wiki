# FLRig HF Scanner wiki
An HF scanner that interfaces with FLRig to automate frequency scanning for phone QSOs.

Both scanner-gui.py and scanner.py are programs that interact with FLRig to control radio transceivers via XML-RPC for QSO scanning. scanner-gui.py provides a GUI interface, while scanner.py is a command-line interface.

scanner-gui.py's GUI interface includes several functions to set the transceiver's frequency to different bands, using threading to run functions in the background. It connects to an FLRig server using a configurable hostname and port number, and sets the transceiver's mode, bandwidth, and initial frequency according to the selected band. Additionally, scanner-gui.py allows the user to adjust the scan's sensitivity to a specific dB and the step size of the scan in 100 Hz increments from 100 to 1000 Hz.

In contrast, scanner.py's command-line interface connects to an FLRig server running on the localhost:12345. It queries the user to set the band or uses the current frequency to select the mode, start, and end frequency, within the limits of General Class ham radio operators. If the current frequency or the user input doesn't match the supported bands, the program exits with an error message. The band limits and step size define the scanning configuration, with sensitivity set to 20 by default.

Overall, both programs provide different interfaces to interact with the same FLRig functionality, with scanner-gui.py offering a more user-friendly GUI interface, while scanner.py provides a lightweight command-line interface.

Code: https://github.com/jrobertfisher/flrig-hf-scanner

## Code Demo
[![YouTube Video Link](https://user-images.githubusercontent.com/21964794/236898118-401852c0-4c71-4c07-880e-2505aefb20db.jpg)](https://youtu.be/N-Tmk0ro_xg)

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