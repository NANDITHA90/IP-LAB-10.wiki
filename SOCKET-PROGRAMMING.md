# PART 1: Construct an asynchronous communication (chat box session) between the clients.
## Client-1 & Client-2.

- There are 2 python scripts.

***

**Server.py**   - which sends the invitation to the client and starts the connection.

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

***

**Client.py**  - which receives the invitation and receives data in the form of messages.

`import time`

`import socket`

`import sys`

`print("\nWelcome to Chat Room\n")`

`print("Initialising....\n")`

`time.sleep(1)`

`s = socket.socket()`

`shost = socket.gethostname()`

`ip = socket.gethostbyname(shost)`

`print(shost, "(", ip, ")\n")`

`host = input("Enter server address: ")`

`name = input("\nEnter your name: ")`

`port = 7777`

`print("\nTrying to connect to ", host, "(", port, ")\n")`

`time.sleep(1)`

`s.connect((host, port))`

`print("Connected...\n")`

`s.send(name.encode())`

`s_name = s.recv(1024)`

`s_name = s_name.decode()`

`print(s_name, "has joined the chat room\nEnter [e] to exit chat room\n")`

`while True:`

`message = s.recv(1024)`

`message = message.decode()`

`print(s_name, ":", message)`

`message = input("Me : ")`

`if message == "[e]":`

`message = "Left chat room!"`

`s.send(message.encode())`

`print("\n")`

`break`

`s.send(message.encode())`

***


### **OUTPUT :**
![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/2be4c520-ec43-4979-87b6-5b85942af1bc)
![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/2f8d7ff1-3724-4596-b39f-1d202acd23ad)

### **CHATTING**
![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/5354bb11-b51a-44e7-8e91-e9c33aeef581)
![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/4cdc4d4d-d8f5-4eb7-8457-ce9e836fbdd7)
![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/c73cfa87-99d3-48ad-9831-9fb89515eba8)

### **Wireshark (Capturing the Packet)**
![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/f415ebd2-0dac-4482-b611-a80bef3372eb)
![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/ae46b9db-2fa7-47f4-bfdf-93a4808dac0b)

Here, we can see the message sent from the server side.

***

# PART 2 : **1-WAY** **Client-Server interaction with RSA Encryption :**

***

**Server.py**

`import socket`

`import rsa`

`#generating the public key and the private key`

`public_key, private_key = rsa.newkeys(2048)`

`with open("public.pem", "wb") as f:`

`f.write(public_key.save_pkcs1("PEM"))`

`with open("private.pem", "wb") as f:`

`f.write(private_key.save_pkcs1("PEM"))`

`#Create a socket`

`server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)`

`#Bind the socket to a specific address and port`

`server_address = ('localhost', 8888)`

`server_socket.bind(server_address)`

`#Listen for incoming connections`

`server_socket.listen(1)`

`print("Waiting for a connection...")`

`#Accept a connection`

`client_socket, client_address = server_socket.accept()`

`print(f"Connection from {client_address}")`

`while True:`

`data = client_socket.recv(1024)`

`if not data:`

`break`

`with open("private.pem", "rb") as f:`

`private_key = rsa.PrivateKey.load_pkcs1(f.read())`

`print(data)`

`plain_text = rsa.decrypt(data, private_key)`

`print(f"Received: {plain_text.decode()}")`

`client_socket.close()`

`server_socket.close()`

***

**Client.py** 

`import socket`

`import rsa `

`#Create a socket`

`client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)`

`#Server address and port`

`server_address = ('localhost', 8888)`

`#Connect to the server`

`client_socket.connect(server_address)`

`while True:`

`message = input("Enter a message: ")`

`msg = message`

`with open("public.pem", "rb") as f:`

`public_key = rsa.PublicKey.load_pkcs1(f.read())`

`#encypting the message with public key`

`message = rsa.encrypt(message.encode(),public_key)`

`client_socket.send(message)`

`if msg == 'exit':`

`break`

`client_socket.close()`

***


### **OUTPUT**
![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/7e9f571f-ce8d-4d89-99ab-37df51661e70)
![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/33962cb3-56f7-4358-be59-04b62052b917)

Here, we can see the encryption taking place on the server side and outputting the decrypted message.

### **Wireshark (Capturing the Packets)**
![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/f2a8d0df-c314-4de5-9ad8-6760d94e0d04)

***


# PART 3 : **2-WAY Communication with RSA**

***
**Server.py**

`import socket`

`import rsa`

`#Load public and private keys from files`

`with open("public.pem", "rb") as f:`

`public_key = rsa.PublicKey.load_pkcs1(f.read())`

`with open("private.pem", "rb") as f:`

`private_key = rsa.PrivateKey.load_pkcs1(f.read())`

`server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)`

`server_address = ('localhost', 54321)`

`server_socket.bind(server_address)`

`server_socket.listen(1)`

`print("Waiting for a connection...")`

`client_socket, client_address = server_socket.accept()`

`print(f"Connection from {client_address}")`

`while True:`
    
`#Receiving message from client`

`client_message = client_socket.recv(1024)`

`print(client_message)`

`client_message = rsa.decrypt(client_message, private_key)`

`print("Client:", client_message.decode())`

`#Sending message from server to client`

`server_response = input("Server: ")`

`client_socket.send(rsa.encrypt(server_response.encode(), public_key))`

`if server_response.lower() == 'exit':`

`break`

`client_socket.close()`

`server_socket.close()`



***

**Client.py** 


`import socket`

`import rsa`

`client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)`

`server_address = ('localhost', 54321)`

`client_socket.connect(server_address)`

`#Load public and private keys from files`

`with open("public.pem", "rb") as f:`

`public_key = rsa.PublicKey.load_pkcs1(f.read())`

`with open("private.pem", "rb") as f:`

`private_key = rsa.PrivateKey.load_pkcs1(f.read())`

`while True:`
    
`#Sending message from client to server`

`client_message = input("Client: ")`

`client_socket.send(rsa.encrypt(client_message.encode(), public_key))`

`#Receiving message from server`
 
`server_response = client_socket.recv(1024)`

`print(server_response)`

`server_response = rsa.decrypt(server_response, private_key)`

`print("Server:", server_response.decode())`

`if client_message.lower() == 'exit':`

`break`

`client_socket.close()`

***

![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/9429bdee-a4ad-494d-a1c3-61dd49c3ba8d)

- FROM **PORT** : **54321**
- TO **PORT** : **60420**
![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/0d9be4d3-b8ea-4a76-ba58-d8045f70eafa)

- FROM **PORT** : **60420**
- TO **PORT** : **54321** 
![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/87480501-3c7d-48a8-8a5c-6cb512e62fb1)

***


# PART 4 : **1-Server & 2-Clients**

***

**Server.py**

`import socket`

`import threading`

`import rsa`

`# generating the public key and the private key`

`public_key, private_key = rsa.newkeys(1024)`

`with open("public.pem", "wb") as f:`

`f.write(public_key.save_pkcs1("PEM"))`

`with open("private.pem", "wb") as f:`

`f.write(private_key.save_pkcs1("PEM"))`

`# Define the server host and port`

`HOST = '0.0.0.0'  # Use '0.0.0.0' to accept connections from any IP address`

`PORT = 12345`

`# Create a socket`

`server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)`

`# Bind the socket to the host and port`

`server_socket.bind((HOST, PORT))`

`# Listen for incoming connections`

`server_socket.listen(2)  # Allow up to 2 clients to connect`

`# List to hold client connections`

`client_connections = []`

`def handle_client(client_socket):`

`while True:`

`try:`

`message = client_socket.recv(1024)`

`print(message)`

`with open("private.pem", "rb") as f:`

`private_key = rsa.PrivateKey.load_pkcs1(f.read())`

`plain_text = rsa.decrypt(message, private_key)`

`plain_text = plain_text.decode('utf-8')`

`print(plain_text)`

`if plain_text=='exit':`

`break`

`if not message:`

`break`

`# Broadcast the message to all connected clients`

`for connection in client_connections:`

`if connection != client_socket:`

`with open("public.pem", "rb") as f:`

`public_key = rsa.PublicKey.load_pkcs1(f.read())`

`plain_text = rsa.encrypt(plain_text.encode(),public_key)`

`#print(plain_text)`

`connection.send(plain_text)`

`except ConnectionResetError:`

`break`

`# Remove the disconnected client from the list`

`client_connections.remove(client_socket)`

`client_socket.close()`

`while True:`

`print("Server is listening for incoming connections...")`

`client_socket, client_address = server_socket.accept()`

`print(f"Accepted connection from {client_address}")`

`client_connections.append(client_socket)`

`# Create a new thread to handle the client`

`client_thread = threading.Thread(target=handle_client, args=(client_socket,))`

`client_thread.start()`

***

**Client.py** 

`import socket`

`import threading`

`import rsa`

`# Define the server host and port`

`HOST = '10.0.2.6'  # Change this to the server's address`

`PORT = 12345`

`def receive_messages(client_socket):`

`while True:`

`try:`

`message = client_socket.recv(1024)`

`with open("private.pem", "rb") as f:`

`private_key = rsa.PrivateKey.load_pkcs1(f.read())`

`plain_text = rsa.decrypt(message, private_key)`

`if plain_text =='exit':`

`break`

`print("\n")`

`print(f"Received: {plain_text.decode()}")`

`except ConnectionResetError:`

`print("Disconnected from the server.")`

`break`

`# Create a socket for the client`

`client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)`

`# Connect to the server`

`client_socket.connect(('0.0.0.0', 12345))`

`# Start a thread to receive and display messages`

`receive_thread = threading.Thread(target=receive_messages, args=(client_socket,))`

`receive_thread.start()`

`# Send messages to the server`

`while True:`

`with open("public.pem", "rb") as f:`

`public_key = rsa.PublicKey.load_pkcs1(f.read())`

`message = input("Enter the message to send : ")`

`msg = message`

`if message == 'exit':`

`break`

`else:`

`message = rsa.encrypt(message.encode(),public_key)`

`client_socket.send(message)`

`print(message)`

***



![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/4fc923b2-cb01-4538-83b6-2e93bb16eaf5)

### **CHATTING**
![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/7ffd6a24-55cd-4a4d-9cce-c887ce361c9a)
![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/c7655cd0-3ccb-419a-9ec8-631d389e5a0a)

Here, we can see the messages going from Client-1 to Client-2 is being encrypted.

### **Wireshark (Capturing the Packets)** 
![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/6245c1c3-0fa2-4fad-a0ac-932d3b07a218)
![image](https://github.com/NANDITHA90/IP-LAB-10/assets/85455463/d92c5764-b06b-4fc5-b8a6-50e4ff1023fd)

Here, we can see the data being transmitted in an encrypted format.


The **Authentication, Confidentiality, and Integrity** in data transfer between two entities are being maintained, as **no data** can be **read or written or understood by other 3rd-parties** during the transferring process as we observed in the Wireshark while capturing the packets.
***
