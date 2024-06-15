# Description 

The BLE-LivePlotter receives data from a Bluetooth low energy module and displays it in a real time plot. 

- Provides basic Uart terminal functionality -> TX and RX communication link 

- Provides live plotting functionality 

- Custom made to receive data from a 3-Axis accelerometer 

- All Data points can be displayed at once or a fixt amount of data points can be displayed in the plot window 

- Combines the BLE scanner example with the "QCustomPlot" library -> provide links 

- The application must be switched between terminal and plot functionality 

- The data format for plotting data must be adjusted for a specific data stream -> link to to the function that handles this 

- The displayed Data can be stored to a file 

- The plot of each acceleration axis can be turned on or off. 

- Software is tested on a macbook pro 2015 with a proteus-e module from Würth and an accelerometer from St Microelectronics (Add type here)

# User Workflow 

- Scan for a device 

- Select the device from drop down menu 

- Select the ble service and the tx and rx characteristic

- Start to send and receive commands via there build in terminal 

- When ready to receive acceleration Data, switch into the plot mode -> button 

- Send the start live plot command 

- View the data stream 


# Features 

1. Scan for Bluetooth low energy devices and connect to them 

2. Send and receive Data to BLE-Characteristics via a Text based interface

3. Receive Data from BLE device and plot them in real time 








