# Exp 11 - Implementation of Huffman Coding
## Name: Sowmiya R
## Reg No: 212225040420

## AIM

To implement Huffman Coding using Python to compress data by assigning variable-length binary codes to characters based on their frequency of occurrence.

## SOFTWARE REQUIRED

1. Python
2. Anaconda – Python 3.7
3. Jupyter Notebook

## ALGORITHM

### Step 1: Get the Input String
- Get a string as input.
- Store the input string in a variable.

### Step 2: Calculate Character Frequency
- Calculate the frequency of occurrence of each character.
- Store the character and its frequency in a dictionary.

### Step 3: Create Tree Nodes
- Create tree nodes containing characters and their frequencies.
- Store the nodes in a list.

### Step 4: Implement Huffman Coding
- Sort the nodes based on their frequencies.
- Select the two nodes with the smallest frequencies.
- Combine them into a new node.
- Repeat until only one node remains.
- The final node represents the Huffman tree.

### Step 5: Generate Huffman Codes
- Traverse the Huffman tree recursively.
- Assign `0` to the left branch and `1` to the right branch.
- Generate binary codes for each character.

### Step 6: Print Huffman Codes
- Display each character along with its corresponding Huffman code.

## PROGRAM

### Step 1: Get the Input String

```python
# Get the input string
input_string = "Sowmiya R"
```

### Step 2: Calculate Frequency of Each Character

```python
# Calculate frequency of each character
frequency = {}

for char in input_string:
    if char in frequency:
        frequency[char] += 1
    else:
        frequency[char] = 1
```

### Step 3: Create Tree Nodes

```python
# Create tree nodes
nodes = [[char, freq] for char, freq in frequency.items()]
```

### Step 4: Main Function to Implement Huffman Coding

```python
# Main function to implement Huffman coding
while len(nodes) > 1:

    # Sort nodes based on frequency
    nodes = sorted(nodes, key=lambda x: x[1])

    # Pick two smallest nodes
    left = nodes.pop(0)
    right = nodes.pop(0)

    # Create a new node with combined frequency
    new_node = [[left, right], left[1] + right[1]]

    nodes.append(new_node)

# The final node is the root of the Huffman tree
huffman_tree = nodes[0]
```

### Step 5: Generate Huffman Codes

```python
# Generate Huffman codes
huffman_codes = {}

def generate_codes(tree, code=""):

    if isinstance(tree[0], str):
        # If it is a leaf node
        huffman_codes[tree[0]] = code

    else:
        # If it is an internal node, recurse
        generate_codes(tree[0][0], code + "0")
        generate_codes(tree[0][1], code + "1")

generate_codes(huffman_tree)
```

### Step 6: Print Characters and Their Huffman Codes

```python
# Print characters and their Huffman codes
print("Character | Huffman Code")
print("-------------------------")

for char, code in huffman_codes.items():
    print(f"    {char}     |    {code}")
```

## OUTPUT

### Print the Characters and Their Huffman Codes

The following output is obtained:

<img width="412" height="201" alt="image" src="https://github.com/user-attachments/assets/c572e953-bffe-4628-987c-356e60050a9d" />


## RESULT

Thus, Huffman Coding was successfully implemented using Python. Character frequencies were calculated, a Huffman tree was constructed, and variable-length binary codes were generated for data compression.

