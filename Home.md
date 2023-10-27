# PART 1: Construct an asynchronous communication (chat box session) between the clients.
### Client-1 & Client-2.

Server.py

`import time`

`import socket`

`import sys`

`print("\nWelcome to Chat Room\n")`

`print("Initialising....\n")`

`time.sleep(1)`

`s = socket.socket()`

`host = socket.gethostname()`

`ip = socket.gethostbyname(host)`

`port = 7777`

`s.bind((host, port))`

`print(host, "(", ip, ")\n")`

`name = input("Enter your name: ")`

`s.listen(1)`

`print("\nWaiting for incoming connections...\n")`

`conn, addr = s.accept()`

`print("Received connection from ", addr[0], "(", addr[1], ")\n")`

`s_name = conn.recv(1024)`

`s_name = s_name.decode()`

`print(s_name, "has connected to the chat room\nEnter [e] to exit chat room\n")`

`conn.send(name.encode())`

`while True:`

`message = input("Me : ")`

`if message == "[e]":`

`message = "Left chat room!"`

`conn.send(message.encode())`

`print("\n")`

`break`

`conn.send(message.encode())`

`message = conn.recv(1024)`

`message = message.decode()`

`print(s_name, ":", message)`


**OUTPUT :**
![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/2be4c520-ec43-4979-87b6-5b85942af1bc)
![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/2f8d7ff1-3724-4596-b39f-1d202acd23ad)

**CHATTING**
![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/5354bb11-b51a-44e7-8e91-e9c33aeef581)
![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/4cdc4d4d-d8f5-4eb7-8457-ce9e836fbdd7)
![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/c73cfa87-99d3-48ad-9831-9fb89515eba8)

**Wireshark (Capturing the Packet)**
![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/f415ebd2-0dac-4482-b611-a80bef3372eb)
![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/ae46b9db-2fa7-47f4-bfdf-93a4808dac0b)


## **1-WAY** **Client-Server interaction with RSA Encryption :**
![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/7e9f571f-ce8d-4d89-99ab-37df51661e70)
![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/33962cb3-56f7-4358-be59-04b62052b917)
![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/f2a8d0df-c314-4de5-9ad8-6760d94e0d04)


## **2-WAY Communication with RSA**

![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/9429bdee-a4ad-494d-a1c3-61dd49c3ba8d)

from Source port : **54321**
to destination port : **60420**
![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/0d9be4d3-b8ea-4a76-ba58-d8045f70eafa)

- FROM **PORT** : **60420**
- TO **PORT** : **54321** 
![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/87480501-3c7d-48a8-8a5c-6cb512e62fb1)



![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/7ffd6a24-55cd-4a4d-9cce-c887ce361c9a)
![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/c7655cd0-3ccb-419a-9ec8-631d389e5a0a)

Capturing the Packets 
![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/6245c1c3-0fa2-4fad-a0ac-932d3b07a218)
![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/d92c5764-b06b-4fc5-b8a6-50e4ff1023fd)
