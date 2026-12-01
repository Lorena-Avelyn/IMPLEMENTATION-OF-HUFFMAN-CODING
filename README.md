# Implementation of Huffman Coding Using Python

## Aim

To implement Huffman Coding to compress data using Python programming.

## Software Required

1. Anaconda – Python 3.7
2. Python

## Algorithm

**Step 1:** Get the input string.

**Step 2:** Calculate the frequency of occurrence of each character in the input string.

**Step 3:** Create tree nodes for each character along with its frequency.

**Step 4:** Sort the nodes based on their frequencies and repeatedly combine the two nodes with the lowest frequencies to construct the Huffman Tree.

**Step 5:** Generate Huffman codes by traversing the Huffman Tree. Assign `0` to the left branch and `1` to the right branch.

**Step 6:** Print each character along with its corresponding Huffman code.

## Program


**Name:** Lorena Avelyn R

**Register Number:** 212224040174


```python
# Step 1: Get the input string
input_string = "LORENA AVELYN R"

# Step 2: Calculate frequency of each character
frequency = {}

for char in input_string:
    if char in frequency:
        frequency[char] += 1
    else:
        frequency[char] = 1

# Step 3: Create tree nodes
nodes = [[char, freq] for char, freq in frequency.items()]

# Step 4: Implement Huffman Coding
while len(nodes) > 1:
    # Sort nodes based on frequency
    nodes = sorted(nodes, key=lambda x: x[1])

    # Pick two smallest nodes
    left = nodes.pop(0)
    right = nodes.pop(0)

    # Create a new node with combined frequency
    new_node = [[left, right], left[1] + right[1]]
    nodes.append(new_node)

# The final node is the Huffman Tree
huffman_tree = nodes[0]

# Step 5: Generate Huffman Codes
huffman_codes = {}

def generate_codes(tree, code=""):
    if isinstance(tree[0], str):
        # If it is a leaf node
        huffman_codes[tree[0]] = code
    else:
        # Traverse left and right branches
        generate_codes(tree[0][0], code + "0")
        generate_codes(tree[0][1], code + "1")

generate_codes(huffman_tree)

# Step 6: Print characters and their Huffman codes
print("Character | Huffman Code")
print("-------------------------")

for char, code in huffman_codes.items():
    print(f"    {char}    |    {code}")
```

## Output

### Print the Characters and Their Huffman Codes

<img width="307" height="232" alt="Screenshot 2026-12-01 231100" src="https://github.com/user-attachments/assets/0824dccf-fc5c-4f1b-9bf4-7e3519849a35" />

## Result

Thus, Huffman Coding was successfully implemented using Python to generate variable-length codes based on character frequencies for data compression.
