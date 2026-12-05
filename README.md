# Lab-Exercise-14---Hash-Algorithm
## AIM:
To implement HASH ALGORITHM

## ALGORITHM:
1.Hash Algorithm is used to convert input data (message) into a fixed-size string, typically a hash value, which uniquely represents the original data.

2.Initialization:
  oChoose a hash function ( H ) (e.g., SHA-256, MD5, etc.).
  oThe message ( M ) to be hashed is input.

3.Message Preprocessing:
  oBreak the message ( M ) into fixed-size blocks. If necessary, pad the message to make it compatible with the block size required by the hash function.
  oFor example, in SHA-256, the message is padded to ensure that its length is a multiple of 512 bits.

4.Hash Calculation:
  oProcess the message block by block, applying the hash function ( H ) iteratively to produce an intermediate hash value.
  oFor SHA-256, each block is processed through a series of logical operations, bitwise manipulations, and modular additions.
  
5.Output:
  oAfter all blocks are processed, the final hash value (digest) is produced, which is a fixed-size output (e.g., 256-bit for SHA-256).
  oThe resulting hash is unique to the input message, meaning even a small change in the message will result in a completely different hash.

6.Security: The strength of the hash algorithm lies in its collision resistance, ensuring that it is computationally infeasible to find two different messages that produce the same hash value

## Program:
```
import hashlib

# Get input message
message = input("Enter the message: ")

# Convert message into bytes
data = message.encode()

# Generate hash value using SHA-512, for SHA-256 change sha256(data) 
hash_object = hashlib.sha512(data)

# Display hash value
print("Original Message:", message)
print("Hash Value:", hash_object.hexdigest())
```

## Output :

Output Bit : SHA512
<img width="1917" height="123" alt="image" src="https://github.com/user-attachments/assets/f45b073f-7b55-4c83-96e9-30c3cc015d5a" />

Output Bit : SHA256
<img width="1917" height="127" alt="image" src="https://github.com/user-attachments/assets/0d222126-d7cd-4854-9a39-c72f7227e135" />

## Result:
The program is executed successfully.
