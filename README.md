# Stop-and-Wait-Protocol
# Name : ARUNACHALAM M
# Reg no : 212225230019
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

# client.py
```


import socket

s = socket.socket()
s.connect(('localhost', 12345))

n = int(input("Enter number of sequence no: "))

for i in range(n):
    frame = input("Enter frame: ")

    s.send(frame.encode())
    print("Frame sent:", frame)

    ack = s.recv(1024).decode()
    print("Acknowledgement received:", ack)

s.send("exit".encode())
s.close()

```
# server.py

```

import socket

s = socket.socket()
s.bind(('localhost', 12345))
s.listen(1)

print("Waiting for client...")
c, addr = s.accept()

while True:
    data = c.recv(1024).decode()

    if data == "exit":
        break

    print("Frame received:", data)
    c.send("ACK".encode())
    print("Acknowledgement sent")

c.close()
s.close()
```
## OUTPUT

<img width="1478" height="465" alt="image" src="https://github.com/user-attachments/assets/a93af3a1-cb7a-4c0e-a45e-e0edc1bb2295" />


## RESULT
Thus, python program to perform stop and wait protocol was successfully executed.
