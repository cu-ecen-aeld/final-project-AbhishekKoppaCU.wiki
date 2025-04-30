### Video Link
https://drive.google.com/file/d/1GtpIw2cY7oigZZ-WM14khmdw1sEdRPi7/view?usp=sharing

### Project Overview
This project involved developing a custom network driver and a user-space system for an embedded Linux device. The goal was to create a reliable way to receive UDP packets, process them through a character device, and allow external user-space applications to access real-time sensor data.

### Network Driver Overview
The custom Linux kernel module pinet was developed to bind to a UDP port and listen for incoming packets. Received sensor values were passed to user-space using a character device interface (/dev/pinet) and a named FIFO pipe for real-time access by other processes. The driver handled packet validation and provided a clean, simple ioctl interface.

## System Design Overview
* A Raspberry Pi running a Yocto-built Linux distribution served as the embedded platform.  
* Sensor data packets were sent over UDP from another device.  
* The pinet driver received the packets, extracted the data, and made it available via /dev/pinet.  
* A user-space daemon read the data and logged it or triggered actions.  
* The system used a named FIFO to allow multiple user-space readers.

## Challenges Faced
* Correctly handling incoming UDP packets inside the kernel driver without memory leaks or invalid access.  
* Designing an efficient way to pass sensor data to user-space while ensuring low latency.  
* Debugging UDP reception and matching network protocol headers manually.

## Lessons learnt
* Gained deep experience in Linux kernel module development, especially with networking and character devices.
* Learned about efficient inter-process communication (IPC) using FIFO pipes in Linux.
* Understood the importance of validating input data thoroughly when working close to the network stack.