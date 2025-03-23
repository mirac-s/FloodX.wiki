# **FloodX - UDP Flood Attack Tool**

## **Introduction**

FloodX is a UDP flood tool designed for educational and network security testing. It allows users to simulate high-volume UDP packet floods to assess network defenses.

## **Installation**

1. Clone the repository:

`git clone https://github.com/mirac-s/FloodX.git`
`cd FloodX`


2. Install dependencies (if necessary):

`pip install -r requirements.txt`



## **Usage**

FloodX uses a simple command-line interface. Below are the key commands:

## Basic Command:

`python3 floodx.py --target <TARGET_IP> --port <PORT> --size <PACKET_SIZE> --processes <NUM_PROCESSES>`

--target: Set the target IP or domain.

--port: Set the target port (default: 80).

--size: Set the packet size in bytes (default: 8192).

--processes: Set the number of processes to run (default: number of CPUs * 20).


**## Example:**

`python3 floodx.py --target 192.168.1.1 --port 80 --size 8192 --processes 8`

This will send 8192-byte UDP packets to 192.168.1.1 on port 80, using 8 processes.

**## Advanced Features**:

Multithreading Support: FloodX utilizes multiple processes to maximize the attack throughput.

Custom Packet Size: Adjust packet size based on the network’s capability to handle large traffic volumes.

Broadcast Support: FloodX can also be set to broadcast mode for targeting multiple machines simultaneously.


**## Disclaimer:**

This tool is meant for educational purposes and should only be used on networks you have permission to test. Unauthorized use of this tool on networks without consent is illegal.

**Contributing**:

FloodX is a growing project, and contributions are welcome! Feel free to submit bug reports, feature requests, or pull requests.