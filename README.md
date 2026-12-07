# 2b IMPLEMENTATION OF SLIDING WINDOW PROTOCOL
## AIM
## ALGORITHM:
1. Start the program.
2. Get the frame size from the user
3. To create the frame based on the user request.
4. To send frames to server from the client side.
5. If your frames reach the server it will send ACK signal to client
6. Stop the Program
## PROGRAM
### client.py
```python
import socket 
s=socket.socket() 
s.bind(('localhost',8000)) 
s.listen(5) 
c,addr=s.accept() 
size=int(input("Enter number of frames to send : ")) 
l=list(range(size)) 
s=int(input("Enter Window Size : ")) 
st=0 
i=0 
while True: 
    while(i<len(l)): 
        st+=s 
        c.send(str(l[i:st]).encode()) 
        ack=c.recv(1024).decode() 
        if ack: 
            print(ack) 
            i+=s 
```
server.py
```python
import socket 
s=socket.socket() 
s.connect(('localhost',8000)) 
while True: 
    print(s.recv(1024).decode()) 
    s.send("acknowledgement recived from the server".encode()) 
```
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/afbde035-1b3c-43c6-8cab-83f9bb6f11ad" />

## OUPUT
<img width="1049" height="236" alt="image" src="https://github.com/user-attachments/assets/b7999626-c8b9-42ef-91c8-30b425f50b6a" />
<img width="1028" height="234" alt="image" src="https://github.com/user-attachments/assets/6d9a8115-0a9f-449e-a010-ef8b76dd3bc9" />

## RESULT
Thus, python program to perform stop and wait protocol was successfully executed
