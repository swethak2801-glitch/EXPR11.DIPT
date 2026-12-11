# EXP_11
### NAME: SWETHA K
### REG NO.: 212225040450
# Huffman-Coding
## Aim
To implement Huffman coding to compress the data using Python.

## Software Required
1. Anaconda - Python 3.7

## Algorithm:
### Step1:
Get the input string.

### Step2:
Create tree nodes.

### Step3:
Main function to implement huffman coding.

### Step4:
calculate frequency of occurence.

### Step5:
print the characters and its huffmancode.
 
## Program:

``` Python
# Step 1: Get the input String

import heapq
from collections import Counter

text = input("Enter the string: ")

print("Input String:", text)
# Step 2: Calculate frequency of occurrence

frequency = Counter(text)

print("Character Frequencies:")
for char, freq in frequency.items():
    display_char = "SPACE" if char == " " else char
    print(display_char, ":", freq)
# Step 3: Create tree nodes

class Node:
    def __init__(self, char=None, freq=0):
        self.char = char
        self.freq = freq
        self.left = None
        self.right = None

    def __lt__(self, other):
        return self.freq < other.freq


heap = []

for char, freq in frequency.items():
    heapq.heappush(heap, Node(char, freq))

print("Number of tree nodes created:", len(heap))
# Step 4: Main function to build Huffman tree

if len(heap) == 0:
    root = None

elif len(heap) == 1:
    root = heap[0]

else:
    while len(heap) > 1:

        left = heapq.heappop(heap)
        right = heapq.heappop(heap)

        merged = Node(freq=left.freq + right.freq)

        merged.left = left
        merged.right = right

        heapq.heappush(heap, merged)

    root = heap[0]

print("Huffman Tree Created Successfully")
# Step 5: Generate Huffman codes

codes = {}

def generate_codes(node, code=""):

    if node is None:
        return

    if node.char is not None:
        if code == "":
            code = "0"

        codes[node.char] = code
        return

    generate_codes(node.left, code + "0")
    generate_codes(node.right, code + "1")


generate_codes(root)

print("Huffman Codes Generated")
# Step 6: Print the characters and its Huffman code

print("\nCharacter\tFrequency\tHuffman Code")
print("----------------------------------------")

for char, huffman_code in sorted(codes.items()):

    display_char = "SPACE" if char == " " else char

    print(
        f"{display_char}\t\t"
        f"{frequency[char]}\t\t"
        f"{huffman_code}"
    )
# Step 7: Encode the original string

encoded_string = "".join(codes[ch] for ch in text)

print("Original String :", text)
print("Encoded String  :", encoded_string)
# Step 8: Calculate original and compressed bits

original_bits = len(text) * 8
compressed_bits = len(encoded_string)

print("Original Bits   :", original_bits)
print("Compressed Bits :", compressed_bits)

if original_bits > 0:
    compression_percentage = (
        (original_bits - compressed_bits) / original_bits
    ) * 100

    print(
        "Compression Percentage:",
        round(compression_percentage, 2),
        "%"
    )

```
## Output:

### Print the characters and its huffmancode
.
<img width="260" height="56" alt="image" src="https://github.com/user-attachments/assets/6442b3d5-9e98-4dcc-bace-318087c5d678" />



.
<img width="497" height="218" alt="image" src="https://github.com/user-attachments/assets/1391f1dd-9abb-4f14-99b9-bcc16d71cb25" />




.
<img width="337" height="77" alt="image" src="https://github.com/user-attachments/assets/b14bb937-fb3e-4a7f-9c69-5eab7b1f94a0" />


## Result
Thus the huffman coding was implemented to compress the data using python programming.
