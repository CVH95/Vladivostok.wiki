# MES system

## Description

The MES system manager of the workcell is implemented using the RESTful protocol. The manager is a client, which is connected to the central RSD server. From that server, it takes the orders with the number of Lego bricks to pack. This program is also connected as a client to the PLC, in order to send order data to the workcell and receive status data from it, which is then forwarded to the server to inform about the progress.

The manager is run from a Raspberry Pi, model 3B. It is connected by WiFi to the RSD server and by Ethernet to the PLC, and in both ways exchanges communication over TCP/IP protocol. To achieve this, it is required to set the routing tables of the Raspberry Pi such that all transmissions with IP addresses on 169.254.X.X are carried on Ethernet. The PLC runs on 169.254.112.197. On the other hand, IPs on 192.168.100.X are held over wlan0 (WiFi). The RSD server is located at 192.168.1.200.

The Raspberry Pi is running on Linux (Raspbian Nov-2018 Desktop version). It can be accessed remotely from a laptop or using an external screen and a keyboard. The program is in the desktop. To execute it from a command line just type the line **./run\_workcell.sh** and the system will start. Initially, it will send a _hi_ message to the PLC and wait for a response. The response can be a number, indicating the state of the workcell, or the word 'new', which means that the PLC is asking for a new order. After receiving this message, the main client routine is executed. 

## Flow diagram: MES protocol

The following diagram shows the working flow of the communication with the MES server.

![mes blocks](https://github.com/CVH95/RSD2018/blob/master/RSD2018/imgs/mes_blocks.png)

## Flow diagram: Communication during order processing.

The following diagram shows the flow of the 3-way communication while the workcell is processing an order.

![plc blocks](https://github.com/CVH95/RSD2018/blob/master/RSD2018/imgs/plc_blocks.png)