# 2a_Stop_and_Wait_Protocol
## AIM 
To write a python program to perform stop and wait protocol
## ALGORITHM
1. Start the program.
2. Get the frame size from the user
3. To create the frame based on the user request.
4. To send frames to server from the client side.
5. If your frames reach the server it will send ACK signal to client
6. Stop the Program
## PROGRAM
SERVER.PY
```
import socket

server = socket.socket()
server.bind(("localhost", 8000))
server.listen(1)

print("Server waiting for connection...")

conn, addr = server.accept()
print("Client connected!")

while True:
    frame = conn.recv(1024).decode()

    if frame.lower() == "exit":
        print("Connection closed")
        break

    print("Received Frame:", frame)

    conn.send("ACK".encode())
    print("ACK sent to client")

conn.close()
server.close()
```
CLIENT.PY
```
import socket

client = socket.socket()
client.connect(("localhost", 8000))

print("Stop and Wait Protocol")

while True:
    frame = input("Enter frame: ")

    client.send(frame.encode())

    if frame.lower() == "exit":
        break

    print("Frame sent:", frame)

    ack = client.recv(1024).decode()
    print("Received:", ack)

client.close()
```
## OUTPUT
<img width="1727" height="1001" alt="image" src="https://github.com/user-attachments/assets/bd8bf202-6b83-4a19-a83b-41dbbeb91ff7" />

## RESULT
Thus, python program to perform stop and wait protocol was successfully executed.
