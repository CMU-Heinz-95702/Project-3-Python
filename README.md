# Project 3 — Blockchain and Signatures (Python)

## 95-702 Distributed Systems for ISM

Carnegie Mellon University — Heinz College

**Assigned:** XXX 2027  
**Due:** XXX 2027

## Principles

One of our primary objectives in this course is to make clear the fundamental distinction between functional and nonfunctional characteristics of distributed systems. The functional characteristics describe the business or organizational purpose of the system. The non-functional characteristics affect the quality of the system. Is it fast? Does it easily interoperate with others? Is it fault tolerant? Is it reliable and secure?

In this project, we will illustrate an important nonfunctional characteristic of blockchain technology - its tamper evident design. We will build a stand-alone blockchain in Task 0 and a distributed system where a remote client interacts with a blockchain API in Task 1. In Task 2, we will work with digital signatures.
## Prerequisites — Working with JSON in Python

This prerequisite section introduces Python's built-in `json` module. If you have already worked with JSON in Project 2 and are comfortable with serialization and deserialization, you may safely skip this section.

JSON (JavaScript Object Notation) is a popular textual data format used to exchange information between applications. JSON and XML are both appropriate for transferring textual data between machines.

Review the following resources:

- [JSON Grammar](https://www.json.org/)
- [Python JSON Documentation](https://docs.python.org/3/library/json.html)

Unlike Java's Gson library, Python's `json` module is included in the standard library. No additional packages or dependencies are required.

### Step 1 — Create a Python Test Project

Create a directory named `TestJSONProject` and open it in Visual Studio Code.

Create a Python file named `main.py`.

### Step 2 — Test JSON Availability

Enter the following code:

```python
import json

print("Hello world!")
print("Python JSON module is available!")
```

Run the program from the VS Code terminal:

```powershell
python main.py
```

Expected output:

```text
Hello world!
Python JSON module is available!
```

### Step 3 — Serialize a Python Object to JSON

Suppose we have a message that we want to serialize to JSON. We may want to transmit this data over a network in an interoperable textual format.

```python
import json

# Create a message
message = {
    "name": "Alice",
    "id": 30
}

# Serialize the message to JSON
message_to_send = json.dumps(message)

# Display the JSON string
print(message_to_send)
```

Expected output:

```json
{"name": "Alice", "id": 30}
```

The `json.dumps()` function converts a JSON-compatible Python object into a JSON string.

### Step 4 — Deserialize JSON into a Python Object

Suppose we receive a JSON string from another application over a network. We can deserialize the JSON string into a Python object without manually parsing the message.

```python
import json

# Simulate receiving a JSON message
some_json = '{"id": 45, "name": "Bob"}'

# Deserialize the JSON string
incoming_message = json.loads(some_json)

# Display the individual values
print(incoming_message["name"])
print(incoming_message["id"])
```

Expected output:

```text
Bob
45
```

The `json.loads()` function converts a JSON string into the corresponding Python object.

### Step 5 — Financial Transaction Warm-Up Exercise

As a warm-up exercise, write a Python program that reads a financial transaction from the keyboard.

The transaction will be expressed as a JSON string containing the following fields:

- `from`
- `to`
- `amount`

Use Python's `json.loads()` function to deserialize the JSON string into a Python object.

Display the individual values and then use `json.dumps()` to display the object in JSON format.

Here is an example execution:

```text
Enter a transaction in JSON format. Include from, to, and amount.
{"from":"Mike","to":"Marty","amount":123.50}
From: Mike
To: Marty
Amount: 123.5
{"from": "Mike", "to": "Marty", "amount": 123.5}
```

It is fine to use a large language model for this exercise. It is also fine to complete the exercise yourself.

This prerequisite exercise is intended to prepare you for the JSON serialization and deserialization requirements in Tasks 1 and 2.

Do not submit this exercise to Gradescope.

---

## Project Overview

In this project, you will develop a simple blockchain application using Python. You will begin by implementing a standalone blockchain simulator, distribute the application using TCP sockets, and then introduce client authentication using RSA digital signatures.

The project consists of three tasks.

| Task | Description |
|---|---|
| Task 0 | A Standalone Blockchain Simulator |
| Task 1 | A Client-Server Blockchain Simulator |
| Task 2 | RSA Digital Signatures |

Each task builds upon the previous task. Complete and test each task before proceeding to the next.

## Learning Objectives

Upon completing this project, you should be able to:

- Understand the basic structure and operation of a blockchain.
- Use SHA-256 cryptographic hashing.
- Implement a proof-of-work algorithm.
- Understand the relationship between mining difficulty and computational effort.
- Detect and repair inconsistencies in a blockchain.
- Develop distributed applications using TCP sockets.
- Exchange messages using JSON.
- Apply the proxy design pattern and separation of concerns.
- Generate RSA public and private keys.
- Generate and verify digital signatures.
- Authenticate client requests in a distributed system.
- Document Python programs using docstrings, type annotations, and pydoc.

## General Assignment Instructions

Use Python and its standard library to complete this project.

Visual Studio Code is recommended as your development environment.

The following Python modules may be useful:

- `hashlib`
- `datetime`
- `time`
- `json`
- `socket`
- `dataclasses`
- `math`
- `secrets`

Do not use FastAPI, Flask, Django, Docker, or HTTP-based communication frameworks for this project.

Tasks 1 and 2 must communicate directly using TCP sockets.

Unlike Project 2, which uses UDP, this project uses TCP for client-server communication.

### Code Documentation and Academic Integrity

Document your modules, classes, constructors, methods, and functions using Python docstrings.

Include comments that explain important implementation decisions and describe what your code is doing and why.

Include your name and email address in your source file documentation.

Maintain good programming style and separation of concerns. You may introduce additional methods where appropriate, provided that the required programming interfaces remain available.

Any code obtained from external sources must be clearly cited using the appropriate URL. If you use a large language model (LLM), include a comment identifying the tool used.

You remain responsible for understanding all submitted code. You may be asked questions about your implementation on examinations, where external sources and LLMs will not be available.

### Project Organization

Maintain separate directories for each task.

```text
Project3/
├── Project3_Task0/
├── Project3_Task1/
└── Project3_Task2/
```

Submit each task separately to its corresponding Gradescope assignment.

Submit only the required Python source files. Do not submit ZIP archives, virtual environments, generated HTML documentation, backup files, or additional directories.

---

## Task 0 — A Standalone Blockchain Simulator

### Overview

In Task 0, you will implement a standalone, non-distributed blockchain simulator.

A blockchain consists of a sequence of blocks. Each block contains transaction data and a reference to the cryptographic hash of the preceding block.

In this project, transaction data consists of simple statements describing transfers of a fictional currency named DSCoin.

For example:

```text
Alice pays Bob 100 DSCoin
```

You will implement the blockchain using two Python classes: `Block` and `BlockChain`.

The blockchain implementation developed in Task 0 will be reused in Tasks 1 and 2.

### Python API Documentation

Study the following API documentation before beginning your implementation.

- [Project 3 API Documentation Overview](https://cmu-heinz-95702.github.io/Project-3-Python/)
- [Block Class Documentation](https://cmu-heinz-95702.github.io/Project-3-Python/Block.html)
- [BlockChain Class Documentation](https://cmu-heinz-95702.github.io/Project-3-Python/BlockChain.html)

The documentation describes the required classes, constructors, methods, parameters, and return types.

The documentation was generated from Python source code using pydoc.

### Learning Objectives

In this task, you will:

- Implement a blockchain using Python classes.
- Compute SHA-256 hashes.
- Implement proof-of-work mining.
- Measure hashing performance.
- Understand mining difficulty.
- Verify blockchain integrity.
- Intentionally corrupt a blockchain.
- Repair a corrupted blockchain.
- Represent blockchain data using JSON.

### Required Project Files

Create a directory named `Project3_Task0` containing the following files:

```text
Project3_Task0/
├── Block.py
└── BlockChain.py
```

| File | Responsibility |
|---|---|
| Block.py | Represents an individual block and implements hashing and proof-of-work. |
| BlockChain.py | Maintains the blockchain and provides the interactive blockchain simulator. |

### Block.py

Create a class named `Block`.

Each block must contain the following information:

| Field | Description |
|---|---|
| Index | Position of the block in the blockchain |
| Timestamp | Time at which the block was created |
| Data | Transaction associated with the block |
| Previous hash | Hash of the preceding block |
| Nonce | Integer used during proof-of-work |
| Difficulty | Required number of leading hexadecimal zeros |

The constructor must accept the following parameters:

```text
Block(index, timestamp, data, difficulty)
```

Refer to the published Block API documentation for the required methods and their signatures.

Your implementation must support calculating a block's hash, performing proof-of-work, accessing and modifying block fields, and representing the block as JSON.

### Calculating a Block Hash

Use the SHA-256 hashing algorithm provided by Python's `hashlib` module.

The hash must be computed from the concatenation of the following block values, in this order:

```text
index + timestamp + data + previous_hash + nonce + difficulty
```

Convert the values to strings before concatenating them.

Encode the resulting string using UTF-8 before computing its SHA-256 hash.

Represent the resulting hash as a 64-character uppercase hexadecimal string.

The same block values must always produce the same hash.

Changing a block's data, timestamp, previous hash, nonce, index, or difficulty must affect its calculated hash.

### Proof-of-Work

Proof-of-work requires finding a hash that begins with a specified number of hexadecimal zeros.

The number of required leading zeros is determined by the block's difficulty.

For example:

| Difficulty | Required Hash Prefix | Expected Number of Hash Attempts |
|---:|---|---:|
| 1 | `0` | 16 |
| 2 | `00` | 256 |
| 3 | `000` | 4,096 |
| 4 | `0000` | 65,536 |
| 5 | `00000` | 1,048,576 |
| 6 | `000000` | 16,777,216 |

To perform proof-of-work, repeatedly calculate the block's hash while changing its nonce until a valid hash is found.

The expected number of hash attempts for difficulty `d` is:

```text
16 ** d
```

The actual number of attempts will vary.

Increasing the difficulty by one increases the expected computational effort by a factor of 16.

Be careful when experimenting with high difficulty values because mining may take a considerable amount of time.

### BlockChain.py

Create a class named `BlockChain`.

This class must maintain an ordered collection of blocks and the blockchain's current chain hash.

Refer to the published BlockChain API documentation for the required programming interfaces.

Your implementation must support:

- Adding blocks to the blockchain.
- Retrieving blocks by index.
- Retrieving the latest block.
- Retrieving the current chain hash.
- Computing the total difficulty.
- Computing the expected total number of hashes.
- Measuring SHA-256 hashing performance.
- Verifying the entire blockchain.
- Repairing a corrupted blockchain.
- Representing the blockchain as JSON.

The interactive main routine must be implemented in `BlockChain.py`.

### Genesis Block

The first block in the blockchain is called the genesis block.

When the standalone application starts, create a genesis block with the following properties:

| Property | Value |
|---|---|
| Index | 0 |
| Data | Genesis |
| Difficulty | 2 |
| Previous hash | Empty string |
| Timestamp | Current timestamp |

The genesis block must be mined using proof-of-work.

The initial blockchain must contain exactly one block.

### Computing Hashes Per Second

Implement a method that estimates the number of SHA-256 hashes your computer can calculate per second.

Perform an experiment consisting of 2,000,000 SHA-256 hash computations using the string:

```text
00000000
```

Measure the execution time and calculate the approximate number of hashes performed per second.

The result will vary depending on your computer and operating environment.

Use this value when displaying the blockchain status.

### Expected Total Hashes

The expected total number of hashes required for the entire blockchain is the sum of the expected hash attempts for every block.

For example, a blockchain containing a difficulty-2 genesis block and three difficulty-4 blocks has the following expected total:

```text
16 ** 2 + 16 ** 4 + 16 ** 4 + 16 ** 4
```

The result is:

```text
196864
```

Do not calculate the expected total hashes by raising 16 to the total difficulty of the entire blockchain.

### Verifying the Blockchain

Your blockchain verification method must verify the integrity of the entire chain.

For each block, verify that:

- Its calculated hash satisfies its difficulty requirement.
- Its previous hash correctly references the preceding block, except for the genesis block.
- The stored chain hash matches the calculated hash of the latest block.

If the blockchain is valid, return the string:

```text
TRUE
```

If the blockchain is invalid, return an appropriate explanation describing the detected problem.

The interactive application must display whether verification succeeded or failed.

### Corrupting the Blockchain

The application must allow the user to choose an existing block and replace its transaction data.

Do not recompute the block's proof-of-work or repair its subsequent hash references during this operation.

This operation intentionally creates an inconsistent blockchain so that its integrity can be tested.

### Repairing the Blockchain

When repairing the blockchain, find the first invalid block and recompute its proof-of-work as necessary.

Repair the hash references and proof-of-work of subsequent affected blocks.

Update the blockchain's final chain hash.

Repairing the blockchain must preserve the modified transaction data. It must not restore the original transaction.

After repairing the blockchain, verification must succeed.

### Running Task 0

Open the `Project3_Task0` directory in Visual Studio Code.

Open a terminal and run:

```powershell
python BlockChain.py
```

The blockchain menu should appear.

### Task 0 Execution

The standalone application must display the following menu:

```text
0. View basic blockchain status.
1. Add a transaction to the blockchain.
2. Verify the blockchain.
3. View the blockchain.
4. Corrupt the chain.
5. Hide the curruption by recomputing hashes.
6. Exit
```

Use the exact menu wording, capitalization, and punctuation shown above.

Display the menu again after completing each operation until the user selects option 6.

#### Option 0 — View Basic Blockchain Status

Selecting option 0 must display the current blockchain status.

Example:

```text
Current size of chain: 1
Difficulty of most recent block: 2
Total difficulty for all blocks: 2
Experimented with 2,000,000 hashes.
Approximate hashes per second on this machine: 3067484
Expected total hashes required for the whole chain: 256.000000
Nonce for most recent block: 23
Chain hash: 009CA7F52F76137CE4E909F1AFFF143FFEBFC8E9BB0352C2CE635B6DA56C7533
```

The hash rate, nonce, and chain hash shown above are illustrative. Your actual values will vary.

#### Option 1 — Add a Transaction

Selecting option 1 must prompt the user for the mining difficulty and transaction data.

The application must create a new block, link it to the previous block, perform proof-of-work, and add it to the blockchain.

Example:

```text
Enter difficulty > 1
4
Enter transaction
Alice pays Bob 100 DSCoin
Total execution time to mine this block was 749 milliseconds
```

The execution time will vary. Your program must print the exact phrase `Total execution time to mine this block was X milliseconds`, where X represents the measured execution time in milliseconds.

For testing purposes, add the following three transactions in the specified order.

| Transaction | Difficulty |
|---|---:|
| Alice pays Bob 100 DSCoin | 4 |
| Bob pays Carol 20 DSCoin | 4 |
| Carol pays Donna 10 DSCoin | 4 |

After adding these transactions, the blockchain should contain four blocks.

Select option 0 to confirm the following status values:

| Field | Expected Value |
|---|---:|
| Current size of chain | 4 |
| Difficulty of most recent block | 4 |
| Total difficulty for all blocks | 14 |
| Experimented hashes | 2,000,000 |
| Expected total hashes required | 196864.000000 |

The latest block's hash must begin with four hexadecimal zeros.

#### Option 2 — Verify the Blockchain

Selecting option 2 must verify the integrity of the entire blockchain.

Example successful verification:

```text
Verifying entire chain
Chain verification: TRUE
Total execution time required to verify the chain was 0 milliseconds
```

If the blockchain is invalid, display:

```text
Chain verification: FALSE
```

Include an appropriate explanation of the detected problem.

#### Option 3 — View the Blockchain

Selecting option 3 must display the entire blockchain as JSON.

The JSON object must contain two top-level fields:

- `ds_chain` — An array containing all blocks in order.
- `chainHash` — The stored hash of the latest block.

Each block must contain the following exact JSON field names.

| Field | JSON Type |
|---|---|
| `index` | Integer |
| `timestamp` | String |
| `Tx` | String |
| `PrevHash` | String |
| `nonce` | Integer |
| `difficulty` | Integer |

Example blockchain containing a genesis block:

```json
{
  "ds_chain": [
    {
      "index": 0,
      "timestamp": "2024-02-16 14:20:10.920",
      "Tx": "Genesis",
      "PrevHash": "",
      "nonce": 23,
      "difficulty": 2
    }
  ],
  "chainHash": "009CA7F52F76137CE4E909F1AFFF143FFEBFC8E9BB0352C2CE635B6DA56C7533"
}
```

The timestamp, nonce, and hash are illustrative values.

**JSON field names are case-sensitive.**

Use the exact field names specified above. The order of fields within a JSON object is not important, but the blocks must appear in their correct order.

Use Python's `json` module to serialize the blockchain.

#### Option 4 — Corrupt the Blockchain

Selecting option 4 must allow the user to identify a block and replace its transaction data.

After adding the three specified transactions, select option 4 and corrupt block 2.

Replace its transaction data with:

```text
Bob pays Tony 30 DSCoin
```

Example interaction:

```text
Enter block ID of block to currupt
2
Enter new data for block 2
Bob pays Tony 30 DSCoin
```

Do not repair the blockchain during this operation.

Select option 2 to verify the corrupted blockchain.

Example:

```text
Verifying entire chain
Chain verification: FALSE
Improper hash on node 2 Does not begin with 0000
Total execution time required to verify the chain was 0 milliseconds
```

The particular validation error may vary depending on the resulting hash.

#### Option 5 — Repair the Blockchain

Selecting option 5 must repair the blockchain by recomputing the necessary hashes and proof-of-work.

Example:

```text
Repairing the entire chain
Total execution time required to repair the chain was 336 milliseconds
```

Select option 2 to verify the blockchain again.

Example:

```text
Verifying entire chain
Chain verification: TRUE
Total execution time required to verify the chain was 0 milliseconds
```

Select option 3 to inspect the repaired blockchain.

Confirm that Block 2 still contains:

```text
Bob pays Tony 30 DSCoin
```

The blockchain must contain four blocks, and the affected hashes and proof-of-work must be consistent.

#### Option 6 — Exit

Selecting option 6 must terminate the application.

### Required Performance Experiments and Analysis

In addition to implementing the blockchain, you must investigate how increasing the difficulty affects its performance.

Run experiments by adding blocks with increasing difficulty values.

Record approximate execution times associated with:

- `addBlock()`
- `isChainValid()`
- `repairChain()`

Investigate the following questions:

1. How does increasing the difficulty affect the time required to mine a block?
2. How does the actual mining time compare with the expected number of hash attempts?
3. Why does verifying a blockchain typically require less computational effort than mining it?
4. How does the location of a corrupted block affect the time required to repair the blockchain?
5. How does the difficulty of affected blocks influence blockchain repair time?

You may organize your results using a table similar to the following:

| Difficulty | Expected Hashes | Mining Time (ms) | Verification Time (ms) | Repair Time (ms), if measured |
|---:|---:|---:|---:|---:|
| 2 | 256 | Record result | Record result | Record result |
| 3 | 4,096 | Record result | Record result | Record result |
| 4 | 65,536 | Record result | Record result | Record result |
| 5 | 1,048,576 | Record result | Record result | Record result |

Include your actual experimental results and observations in comments within the `main()` routine of `BlockChain.py`.

Your analysis must be detailed and clear. Be specific and include measured or approximate execution times.

Do not submit a separate document for this analysis.

### Python Documentation Requirements

Document your classes, constructors, methods, and functions using Python docstrings.

Use Python type annotations where appropriate.

Inspect your documentation using:

```powershell
python -m pydoc Block
python -m pydoc BlockChain
```

You may generate HTML documentation using:

```powershell
python -m pydoc -w Block
python -m pydoc -w BlockChain
```

Refer to the published API documentation to ensure that your implementation provides the required interfaces.

### Testing Requirements

Before submitting, verify that:

- The application starts successfully.
- The genesis block is mined with difficulty 2.
- The blockchain status displays the required information.
- All three specified transactions are added in the correct order.
- All blocks satisfy their difficulty requirements.
- The blockchain contains four blocks after adding the three transactions.
- Blockchain verification succeeds before corruption.
- The blockchain is displayed using the required JSON structure.
- Corrupting block 2 causes verification to fail.
- Repairing the blockchain restores its integrity.
- The replacement transaction remains in the repaired blockchain.
- The application exits when option 6 is selected.
- Performance experiments and timing analysis are documented.

### Common Mistakes to Avoid

- Using incorrect class or method names.
- Using incorrect SHA-256 hash calculations.
- Concatenating block fields in the wrong order.
- Failing to link blocks using the previous hash.
- Calculating the expected total hashes incorrectly.
- Creating a genesis block without performing proof-of-work.
- Using incorrect JSON field names.
- Omitting `ds_chain` or `chainHash` from the JSON output.
- Automatically re-mining a block when corrupting it.
- Repairing only one block when subsequent blocks are affected.
- Restoring the original transaction instead of repairing the modified blockchain.
- Changing the required menu wording.
- Introducing unnecessary input prompts that interfere with automated testing.
- Omitting the required performance analysis.
- Using excessively high mining difficulties that cause execution timeouts.

### Grading Rubric (Things We Are Looking For)

-  The execution (as shown by the console interaction) is correct and includes the same tests as above — using the **same names (Alice, Bob, Carol)** and in the **same order**.
-  The code is well documented using appropriate Python docstrings and comments.
-  The analysis in the main routine of `BlockChain.py` is detailed and clear. Within your comments in the main routine, describe how the system behaves as the difficulty level increases. Run experiments by adding new blocks with increasing difficulties. Describe what you find. Be specific and include approximate execution times associated with `addBlock()`, `isChainValid()`, and `repairChain()`.
-  The code illustrates separation of concerns and good programming style.

### Submission Details

Submit your work to Gradescope under **Project 3 Task 0**.

Submit only the following two Python source files:

- `Block.py`
- `BlockChain.py`

Ensure your filenames match exactly.

Your performance analysis must be included in comments within the main routine of `BlockChain.py`.

Do not submit ZIP archives, generated HTML documentation, backup files, virtual environments, or additional files.

---
## Task 1 — A Client-Server Blockchain Simulator

### Overview

The client-side execution of Task 1 will appear the same as in Task 0. The primary difference is that, behind the scenes, there will be a client-server interaction using JSON over TCP sockets.

The blockchain will exist on the server. The client will make requests for blockchain operations over a TCP socket.

The client will be responsible for the menu-driven interaction and communication with the server. The server will be responsible for maintaining the blockchain and processing client requests.

If the client exits, the server must continue running and handle new requests with the existing blockchain intact.

### Python API Documentation

Study the following API documentation before beginning your implementation.

- [Task 1 API Documentation Overview](https://cmu-heinz-95702.github.io/Project-3-Python/task1/)
- [Block](https://cmu-heinz-95702.github.io/Project-3-Python/task1/Block.html)
- [BlockChain](https://cmu-heinz-95702.github.io/Project-3-Python/task1/BlockChain.html)
- [RequestMessage](https://cmu-heinz-95702.github.io/Project-3-Python/task1/RequestMessage.html)
- [ResponseMessage](https://cmu-heinz-95702.github.io/Project-3-Python/task1/ResponseMessage.html)
- [ServerTCP](https://cmu-heinz-95702.github.io/Project-3-Python/task1/ServerTCP.html)
- [ClientTCP](https://cmu-heinz-95702.github.io/Project-3-Python/task1/ClientTCP.html)

The documentation was generated from Python source code using pydoc.

### Learning Objectives

In this task, you will:

- Distribute the standalone blockchain application developed in Task 0.
- Develop a client-server application using TCP sockets.
- Exchange requests and responses using JSON.
- Apply the proxy design pattern.
- Demonstrate separation of concerns.
- Maintain application state on a server independently of the client.

### Implementation Requirements

Use Python's standard library for this assignment.

The following modules may be useful:

- `socket`
- `json`
- `hashlib`
- `datetime`
- `time`
- `dataclasses`

Do not use FastAPI, Flask, Django, HTTP-based frameworks, Docker, or additional third-party networking libraries.

Your application must communicate directly using TCP sockets.

The server must listen on port `7777`.

Use UTF-8 encoding and newline-delimited JSON messages. Each JSON request and response must end with a newline character.

### Required Project Files

Create a separate directory for Task 1 containing the following files:

```text
Project3_Task1/
├── Block.py
├── BlockChain.py
├── RequestMessage.py
├── ResponseMessage.py
├── ServerTCP.py
└── ClientTCP.py
```

Reuse your `Block.py` and `BlockChain.py` implementations from Task 0.

| File | Responsibility |
|---|---|
| Block.py | Represents a blockchain block and performs proof-of-work. |
| BlockChain.py | Maintains, verifies, and repairs the blockchain. |
| RequestMessage.py | Encapsulates client requests. |
| ResponseMessage.py | Encapsulates server responses. |
| ServerTCP.py | Hosts the blockchain and processes TCP requests. |
| ClientTCP.py | Provides the user interface and communicates with the server. |

### Client-Server Architecture

```text
ClientTCP.py
     |
     | JSON Request over TCP
     v
ServerTCP.py
     |
     v
BlockChain.py
     |
     v
Block.py

ServerTCP.py
     |
     | JSON Response over TCP
     v
ClientTCP.py
```

The client must not maintain its own independent blockchain. All blockchain operations must be performed on the server.

The client should use a proxy to encapsulate communication with the server.

### Request Messages

Create a class named `RequestMessage` to encapsulate requests sent from the client to the server.

The request message must contain the following fields:

| Field | Python type | Description |
|---|---|---|
| operation | str | Blockchain operation to perform. |
| index | int | Block index, or -1 when not applicable. |
| difficulty | str | Requested mining difficulty. |
| data | str | Transaction or replacement block data. |

Example status request:

```json
{
  "operation": "status",
  "index": -1,
  "difficulty": "",
  "data": ""
}
```

Example add request:

```json
{
  "operation": "add",
  "index": -1,
  "difficulty": "4",
  "data": "Alice pays Bob 100 DSCoin"
}
```

Example corruption request:

```json
{
  "operation": "corrupt",
  "index": 2,
  "difficulty": "",
  "data": "Bob pays Tony 30 DSCoin"
}
```

Your `RequestMessage` class should support conversion to and from a Python dictionary using `to_dict()` and `from_dict()`.

Use Python's `json.dumps()` and `json.loads()` for JSON serialization and deserialization.

### Response Messages

Create a class named `ResponseMessage` to encapsulate responses sent from the server to the client.

| Field | Python type | Description |
|---|---|---|
| status | str | success or error |
| message | str | Description of the operation result. |
| data | str | JSON-encoded result data, when applicable. |
| executionTime | int | Execution time in milliseconds. |

Example response:

```json
{
  "status": "success",
  "message": "Chain verification: TRUE",
  "data": "",
  "executionTime": 0
}
```

Your `ResponseMessage` class should support conversion to and from a Python dictionary.

**JSON field names are case-sensitive. Use the exact names provided.**

### Operation Name Mapping

The operation field must exactly match the following strings:

| Menu option | Operation | Required additional fields |
|---|---|---|
| 0 | status | None |
| 1 | add | difficulty, data |
| 2 | verify | None |
| 3 | view | None |
| 4 | corrupt | index, data |
| 5 | repair | None |
| 6 | Local client exit | None |

Option 6 must terminate only the client. It must not shut down the server.

### Server Implementation Requirements

Your server must:

1. Create and maintain a blockchain.
2. Create a genesis block with difficulty 2.
3. Compute the approximate number of SHA-256 hashes per second using an experiment involving 2,000,000 hashes.
4. Listen for TCP connections on port 7777.
5. Receive and deserialize JSON requests.
6. Process the requested blockchain operation.
7. Serialize and return a JSON response.
8. Display each incoming request and outgoing response.
9. Display the number of blocks on the chain after each request.
10. Continue accepting requests after the client exits.

The blockchain must be created once when the server starts, not each time a client connects.

### Client Implementation Requirements

Your client must:

1. Display the menu.
2. Accept user input.
3. Construct a RequestMessage for the selected operation.
4. Send the JSON request to the server using TCP.
5. Receive and deserialize the server response.
6. Display the operation result.
7. Continue displaying the menu until the user selects option 6.

### Task 1 Client-Side Execution

The client menu must appear as follows:

```text
0. View basic blockchain status.
1. Add a transaction to the blockchain.
2. Verify the blockchain.
3. View the blockchain.
4. Corrupt the chain.
5. Hide the curruption by recomputing hashes.
6. Exit
```

Use the exact menu wording, capitalization, and punctuation shown above.

#### Option 0 — View Basic Blockchain Status

When the user selects option 0, display the blockchain status.

Example:

```text
Current size of chain: 1
Difficulty of most recent block: 2
Total difficulty for all blocks: 2
Experimented with 2,000,000 hashes.
Approximate hashes per second on this machine: 2363870
Expected total hashes required for the whole chain: 256.000000
Nonce for most recent block: 40
Chain hash: 0055C6884F12C60F31767B93064C284A890777E9DAC729202EFA0D37099E2B21
```

The hash rate, nonce, timestamp, and chain hash will vary between executions.

The status response must contain a JSON-encoded string in its `data` field with the following keys:

- currentSizeOfChain
- difficultyOfMostRecentBlock
- totalDifficultyForAllBlocks
- experimentedHashes
- approximateHashesPerSecond
- expectedTotalHashesRequired
- nonceForMostRecentBlock
- chainHash

#### Option 1 — Add a Transaction

Prompt the user for the difficulty and transaction.

```text
Enter difficulty > 1
4
Enter transaction
Alice pays Bob 100 DSCoin
Total execution time to add this block was 3 milliseconds
```

The server must perform proof-of-work and add the new block to the blockchain.

Add the following three transactions in the specified order, using difficulty 4 for each:

| Transaction | Difficulty |
|---|---:|
| Alice pays Bob 100 DSCoin | 4 |
| Bob pays Carol 20 DSCoin | 4 |
| Carol pays Donna 10 DSCoin | 4 |

After adding these transactions, the blockchain should contain four blocks, including the genesis block.

The total difficulty should be 14, and the expected total hashes should be 196864.000000.

#### Option 2 — Verify the Blockchain

The server must verify the integrity of the entire blockchain.

Example:

```text
Verifying entire chain
Chain verification: TRUE
Total execution time required to verify the chain was 0 milliseconds
```

If the blockchain is invalid, display:

```text
Chain verification: FALSE
```

Include an appropriate explanation of the detected problem.

#### Option 3 — View the Blockchain

The server must return the blockchain as JSON.

The blockchain JSON must contain:

- A top-level array named `ds_chain`.
- A top-level string named `chainHash`.

Each block must contain these exact field names:

| Field | Type |
|---|---|
| index | Integer |
| timestamp | String |
| Tx | String |
| PrevHash | String |
| nonce | Integer |
| difficulty | Integer |

Example blockchain containing only the genesis block:

```json
{
  "ds_chain": [
    {
      "index": 0,
      "timestamp": "2026-11-30 09:56:02.854",
      "Tx": "Genesis",
      "PrevHash": "",
      "nonce": 40,
      "difficulty": 2
    }
  ],
  "chainHash": "0055C6884F12C60F31767B93064C284A890777E9DAC729202EFA0D37099E2B21"
}
```

The blockchain object must be serialized as a JSON string inside the response message's `data` field.

#### Option 4 — Corrupt the Blockchain

Allow the user to select a block and enter replacement transaction data.

For testing, corrupt block 2 using:

```text
Bob pays Tony 30 DSCoin
```

The server must change the block's transaction data without recomputing its proof-of-work.

After corruption, verify the blockchain. Verification should return FALSE for this test.

#### Option 5 — Repair the Blockchain

The server must repair the blockchain by recomputing the necessary hashes and proof-of-work.

Example:

```text
Repairing the entire chain
Total execution time required to repair the chain was 228 milliseconds
```

Repair the first invalid block and the subsequent affected blocks.

The replacement transaction must remain in the blockchain.

After repairing the blockchain, verify it again. Verification should return TRUE.

#### Option 6 — Exit

Selecting option 6 must terminate the client application.

The server must remain running.

Restart the client and confirm that the blockchain still contains all previously added transactions.

### Task 1 Server-Side Execution

The server must display incoming JSON requests, outgoing JSON responses, and the number of blocks on the chain after each visit.

Example:

```text
Blockchain server running on port 7777

We have a visitor
{"operation":"verify","index":-1,"difficulty":"","data":""}
{"status":"success","message":"Chain verification: TRUE","data":"","executionTime":0}
Number of Blocks on Chain == 4
```

The server must produce similar output for each blockchain operation.

### Running the Application

Open your Task 1 directory in VS Code.

Open two separate terminals.

#### Terminal 1 — Server

Run:

```powershell
python ServerTCP.py
```

The server should display:

```text
Blockchain server running on port 7777
```

Leave the server running.

#### Terminal 2 — Client

Run:

```powershell
python ClientTCP.py
```

The blockchain menu should appear.

Perform all blockchain operations using the client terminal. Observe the JSON requests and responses in the server terminal.

When testing is complete, select option 6 in the client terminal and press Ctrl+C in the server terminal.

### Testing Requirements

Before submitting, perform the following tests:

-  Start the server and client.
-  View the initial blockchain status.
-  Add the three specified difficulty-4 transactions.
-  Confirm the blockchain contains four blocks.
-  Verify the blockchain.
-  View the blockchain JSON.
-  Corrupt block 2.
-  Confirm verification returns FALSE.
-  Repair the blockchain.
-  Confirm verification returns TRUE.
-  Inspect the repaired blockchain JSON.
-  Exit the client without stopping the server.
-  Restart the client and confirm blockchain state is preserved.
-  Verify all server-side JSON logging.

### Code Documentation

Document your modules, classes, functions, and methods using Python docstrings.

Explain the purpose of your code, its parameters, return values, and important implementation decisions.

Use pydoc to inspect your documentation:

```powershell
python -m pydoc Block
python -m pydoc BlockChain
python -m pydoc RequestMessage
python -m pydoc ResponseMessage
python -m pydoc ServerTCP
python -m pydoc ClientTCP
```

You may also generate HTML documentation:

```powershell
python -m pydoc -w Block BlockChain RequestMessage ResponseMessage ServerTCP ClientTCP
```

Maintain separation of concerns and good programming style.

Any code obtained from external sources must be cited. If you use a large language model, include a comment identifying the tool used. You remain responsible for understanding all submitted code.

### Submission Details

Submit the following six Python source files to the Project 3 Task 1 assignment in Gradescope:

- `Block.py`
- `BlockChain.py`
- `RequestMessage.py`
- `ResponseMessage.py`
- `ServerTCP.py`
- `ClientTCP.py`

Submit the six individual Python files.

Do not submit ZIP archives, generated HTML documentation, backup files, virtual environments, or additional directories.

Ensure that your filenames match the required names exactly.

### Submission Checklist

-  All six required Python files are included.
-  The server uses TCP port 7777.
-  JSON requests and responses use the correct field names.
-  All six blockchain operations work correctly.
-  Blockchain corruption is detected.
-  Blockchain repair works correctly.
-  Blockchain state persists after client disconnection.
-  Server-side logging is present.
-  Code is documented using Python docstrings.
-  No prohibited frameworks or third-party networking libraries are used.

### Grading Rubric (Things We Are Looking For)

- Correct client-server architecture using JSON over TCP sockets.
- Well-designed JSON request messages using `RequestMessage.py`.
- Well-designed JSON response messages using `ResponseMessage.py`.
- Proper separation of concerns using the proxy design pattern.
- Successful automated testing.

## Task 2: RSA Digital Signatures

Task 2 illustrates client authentication using digital signatures. In this task, you will extend your work from Task 1 by implementing RSA key generation, digital signatures, client identification, and server-side signature verification.

This task is modeled after the way blockchain clients authenticate requests. In Ethereum, transactions require gas, which represents the computational resources used to execute a transaction. Gas fees are paid using Ether (ETH), the native currency of Ethereum. Clients must identify themselves and demonstrate control of their private keys when submitting transactions.

In our simplified blockchain application, each client will generate an RSA key pair, derive a client ID from its public key, and digitally sign each request sent to the server.

### Task 2 API Documentation

Review the following Python API documentation before beginning your implementation.

| Module             | API Documentation                                                                                           |
| ------------------ | ----------------------------------------------------------------------------------------------------------- |
| Task 2 Overview    | [Task 2 API Documentation](https://cmu-heinz-95702.github.io/Project-3-Python/task2/)                       |
| Block              | [Block.html](https://cmu-heinz-95702.github.io/Project-3-Python/task2/Block.html)                           |
| BlockChain         | [BlockChain.html](https://cmu-heinz-95702.github.io/Project-3-Python/task2/BlockChain.html)                 |
| RequestMessage     | [RequestMessage.html](https://cmu-heinz-95702.github.io/Project-3-Python/task2/RequestMessage.html)         |
| ResponseMessage    | [ResponseMessage.html](https://cmu-heinz-95702.github.io/Project-3-Python/task2/ResponseMessage.html)       |
| SigningClientTCP   | [SigningClientTCP.html](https://cmu-heinz-95702.github.io/Project-3-Python/task2/SigningClientTCP.html)     |
| VerifyingServerTCP | [VerifyingServerTCP.html](https://cmu-heinz-95702.github.io/Project-3-Python/task2/VerifyingServerTCP.html) |

### Learning Objectives

After completing this task, you should be able to:

- Generate RSA public and private keys using Python.
- Derive a client identifier from an RSA public key.
- Generate digital signatures using SHA-256 and RSA.
- Verify digital signatures on a remote server.
- Authenticate client requests before performing blockchain operations.
- Detect unauthorized modifications to signed messages.
- Exchange signed JSON messages using TCP sockets.
- Apply the proxy design pattern to distributed applications.
- Document Python classes, methods, and functions using docstrings and pydoc.

### Project Setup

Create a new project directory named `Project3_Task2`.

Copy your completed Task 1 implementation into this directory.

Rename the following files:

| Task 1 Filename | Task 2 Filename         |
| --------------- | ----------------------- |
| `ClientTCP.py`  | `SigningClientTCP.py`   |
| `ServerTCP.py`  | `VerifyingServerTCP.py` |

Reuse your `Block.py`, `BlockChain.py`, and `ResponseMessage.py` files from Task 1.

Modify `RequestMessage.py` to support the additional authentication fields required in Task 2.

Your project should contain the following files:

```text
Project3_Task2/
├── Block.py
├── BlockChain.py
├── RequestMessage.py
├── ResponseMessage.py
├── SigningClientTCP.py
└── VerifyingServerTCP.py
```

Use Python's standard library for TCP communication, JSON serialization, SHA-256 hashing, random number generation, and RSA arithmetic.

Do not use FastAPI, Flask, HTTP-based communication, or cryptographic libraries that abstract away the RSA signing and verification operations.

### Task 2 Requirements

Make the following modifications to your work in Task 1.

1. Rename your client and server files to `SigningClientTCP.py` and `VerifyingServerTCP.py`.

2. The client must remain interactive and menu-driven. It must transmit requests to the server and provide an option to exit.

3. Each time the client program starts, it must generate a new RSA public and private key pair and display the generated keys to the user.

4. The client must compute its ID using the least significant 20 bytes of the SHA-256 hash of its public key. The public key consists of the integers `e` and `n`, which must be concatenated as decimal strings before hashing.

5. The client must transmit its client ID and public key with every request.

6. The client must digitally sign every request using its private key. The signature must be computed using the SHA-256 hash of the required request values.

7. Before servicing any request, the server must perform two checks:

   - Does the supplied public key hash to the supplied client ID?
   - Is the digital signature valid for the supplied request?

8. If both checks succeed, the server must perform the requested blockchain operation as it did in Task 1.

9. If either check fails, the server must reject the request and return the message:

   ```text
   Error in request
   ```

10. The client must retain the same RSA key pair and client ID throughout a single execution. Restarting the client must generate a new key pair and client ID.

11. The server must remain running across client restarts and maintain the existing blockchain in memory.

12. As in Task 1, use a proxy design to encapsulate communication between the client and server.

### RSA Key Generation

RSA is an asymmetric cryptographic algorithm that uses a public key and a private key.

The public key consists of:

```text
(e, n)
```

The private key consists of:

```text
(d, n)
```

To generate an RSA key pair:

1. Generate two distinct large random prime numbers, `p` and `q`.

2. Compute the modulus:

   ```text
   n = p * q
   ```

3. Compute Euler's totient:

   ```text
   phi = (p - 1) * (q - 1)
   ```

4. Select a public exponent `e` that is relatively prime to `phi`. A commonly used public exponent is `65537`.

5. Compute the private exponent `d` as the multiplicative inverse of `e` modulo `phi`.

6. Use `(e, n)` as the public key.

7. Use `(d, n)` as the private key.

For this educational assignment, you may generate two 400-bit probable prime numbers.

Python supports arbitrary-precision integers and modular arithmetic without requiring a separate big-integer library.

The following Python operations may be useful:

| Python Operation                | Purpose                                    |
| ------------------------------- | ------------------------------------------ |
| `secrets.randbits()`            | Generate random integers                   |
| `math.gcd()`                    | Compute the greatest common divisor        |
| `pow(e, -1, phi)`               | Compute the modular multiplicative inverse |
| `pow(value, exponent, modulus)` | Perform modular exponentiation             |
| `hashlib.sha256()`              | Compute a SHA-256 hash                     |
| `int.from_bytes()`              | Convert hash bytes into an integer         |

You may implement a probabilistic primality test, such as the Miller-Rabin primality test, to generate large probable prime numbers.

Document and cite any external algorithms or code used in your implementation.

**Important:** This assignment uses textbook RSA to illustrate the mathematical principles behind digital signatures. It is not intended to provide production-grade cryptographic security. Displaying private keys is required for this educational exercise only. Never display or publish real private keys.

### Computing the Client ID

The client ID is derived from the client's RSA public key.

To compute the client ID:

1. Convert `e` and `n` to decimal strings.
2. Concatenate the two strings without spaces or separators.
3. Encode the resulting string using UTF-8.
4. Compute its SHA-256 hash.
5. Extract the last 20 bytes of the hash.
6. Convert those bytes to a hexadecimal string.

The resulting client ID must contain 40 hexadecimal characters.

Conceptually:

```text
clientID = last20BytesOf(SHA256(str(e) + str(n)))
```

Use lowercase hexadecimal characters when representing the client ID.

The server must independently perform the same computation using the public key included in each request.

Do not use the first 20 bytes of the hash.

### Digitally Signing a Request

The client must sign every blockchain request before sending it to the server.

First, construct the message to be signed. Next, compute the SHA-256 hash of that message and convert the resulting hash into a non-negative integer.

Use the RSA private exponent `d` and modulus `n` to calculate the signature.

The mathematical operation is:

```text
signature = hash_integer^d mod n
```

In Python, modular exponentiation is performed using the three-argument form of `pow()`.

The resulting signature must be transmitted as a decimal string in the JSON request.

When converting the SHA-256 hash to an integer, ensure that the resulting value is non-negative.

Unlike Java's `BigInteger`, Python's `int.from_bytes()` supports explicitly specifying whether the integer is signed or unsigned. You do not need to prepend a padding byte to obtain a non-negative integer.

### Verifying a Digital Signature

The server must reconstruct the message that was originally signed by the client.

The server then computes the SHA-256 hash of the reconstructed message and converts the hash into a non-negative integer.

Using the client's public exponent `e` and modulus `n`, the server computes:

```text
recovered_hash = signature^e mod n
```

The signature is valid if the recovered hash equals the independently computed message hash.

The server must also independently compute the client ID from the supplied public key.

A request may only be processed when both the client ID and the digital signature are valid.

### Client-Server Architecture

Task 2 continues to use the TCP client-server architecture introduced in Task 1.

```text
SigningClientTCP
        |
        | User selects an operation
        |
        v
BlockchainProxy
        |
        | Construct request
        | Attach client ID and public key
        | Generate RSA signature
        |
        v
Signed JSON Request
        |
        | TCP Socket - Port 7777
        |
        v
VerifyingServerTCP
        |
        | Verify client ID
        | Verify digital signature
        |
        v
Blockchain Operation
        |
        v
JSON Response
        |
        v
SigningClientTCP
```

Use Python's `socket` module to implement TCP communication.

The server must listen on port `7777`.

Use UTF-8 encoding and newline-delimited JSON messages. Each JSON request and response must end with a newline character so that the receiving program can determine where the message ends.

The server must maintain a single blockchain in memory and accept successive client connections.

### RequestMessage.py

Extend your Task 1 `RequestMessage` class to include the additional authentication information required for Task 2.

The request must contain the following eight fields.

| Field        | JSON Type | Description                                   |
| ------------ | --------- | --------------------------------------------- |
| `operation`  | String    | Blockchain operation to perform               |
| `index`      | Integer   | Block index, or `-1` when not applicable      |
| `difficulty` | String    | Mining difficulty, or an empty string         |
| `data`       | String    | Transaction data, or an empty string          |
| `clientID`   | String    | Client identifier derived from the public key |
| `publicKeyE` | String    | RSA public exponent                           |
| `publicKeyN` | String    | RSA modulus                                   |
| `signature`  | String    | RSA digital signature                         |

Field names are case-sensitive and must match exactly.

The following is an illustrative signed request:

```json
{
  "operation": "add",
  "index": -1,
  "difficulty": "2",
  "data": "Alice pays Bob 100 DSCoin",
  "clientID": "0123456789abcdef0123456789abcdef01234567",
  "publicKeyE": "65537",
  "publicKeyN": "123456789...",
  "signature": "987654321..."
}
```

The public modulus, client ID, and signature shown above are illustrative placeholders. They are not valid authentication values.

Your client must generate the actual values dynamically.

Never include the private exponent `d` in a request sent to the server.

#### Required RequestMessage Interfaces

Refer to the published API documentation for the required interfaces.

| Method               | Description                                         |
| -------------------- | --------------------------------------------------- |
| `getMessageToSign()` | Return the concatenated request values to be signed |
| `to_dict()`          | Convert the request into a Python dictionary        |
| `from_dict()`        | Construct a request from a Python dictionary        |

Use Python's `json` module to serialize and deserialize request messages.

### What to Sign

**CRITICAL:** The message to be signed must contain only the concatenation of the following four request values, in this exact order:

```text
operation + index + difficulty + data
```

Convert the integer `index` to a string before concatenating the values.

Do not include:

- JSON field names.
- JSON punctuation.
- Additional spaces or separators.
- `clientID`.
- `publicKeyE`.
- `publicKeyN`.
- `signature`.

For example, consider the following request values:

```text
operation = "add"
index = -1
difficulty = "2"
data = "Alice pays Bob 100 DSCoin"
```

The resulting message to be signed is:

```text
add-12Alice pays Bob 100 DSCoin
```

Both the client and server must construct exactly the same message before performing the RSA signing or verification operation.

### ResponseMessage.py

Use the same `ResponseMessage` class from Task 1.

No changes to the response message structure are required.

| Field           | JSON Type | Description                              |
| --------------- | --------- | ---------------------------------------- |
| `status`        | String    | `"success"` or `"error"`                 |
| `message`       | String    | Description of the operation result      |
| `data`          | String    | Operation-specific response data         |
| `executionTime` | Integer   | Operation execution time in milliseconds |

Example successful response:

```json
{
  "status": "success",
  "message": "Total execution time to add this block was 25 milliseconds",
  "data": "",
  "executionTime": 25
}
```

If the client ID or signature is invalid, the server must return:

```json
{
  "status": "error",
  "message": "Error in request",
  "data": "",
  "executionTime": 0
}
```

Rejected requests must not modify the blockchain.

For the `status` and `view` operations, continue to serialize the operation-specific JSON into the `data` string, as required in Task 1.

### SigningClientTCP.py

The signing client is responsible for interacting with the user, generating RSA keys, constructing requests, signing requests, and displaying server responses.

The client must:

1. Generate a new RSA key pair when the program starts.
2. Display the public and private key values.
3. Compute and display the client ID.
4. Present the blockchain menu.
5. Construct a request based on the user's selection.
6. Include the client ID and public key in the request.
7. Digitally sign the request.
8. Send the signed JSON request to the server.
9. Receive and display the server response.
10. Continue processing menu selections until the user exits.

Use a proxy class to encapsulate the networking and request-signing logic.

The interactive client should not directly perform blockchain operations. All blockchain operations must be performed by the server.

### VerifyingServerTCP.py

The verifying server is responsible for authenticating requests and performing blockchain operations.

The server must:

1. Create and initialize a blockchain containing a genesis block with difficulty 2.
2. Compute the approximate number of SHA-256 hashes per second using the 2,000,000-hash experiment from the previous tasks.
3. Listen for incoming TCP connections on port `7777`.
4. Receive and deserialize incoming JSON requests.
5. Extract the client's ID, public key, and signature.
6. Independently compute the expected client ID.
7. Verify the RSA digital signature.
8. Reject the request if either authentication check fails.
9. Execute the requested blockchain operation if authentication succeeds.
10. Return a JSON response to the client.
11. Continue running after the client disconnects.

Authentication must occur before any blockchain operation is performed.

Missing authentication fields, invalid signatures, and mismatched client IDs must result in an error response.

### Client Console Output Requirements

Each time the client starts, display the generated RSA key information.

Example:

```text
Generating a new RSA key pair (this may take a moment)...
Client Key Pair:
Public Key (e): 65537
Public Key (n): ...
Private Key (d): ...
Client ID: ...
```

The actual public modulus, private exponent, and client ID will vary each time the client starts.

After displaying the RSA key information, present the same menu used in the previous tasks:

```text
0. View basic blockchain status.
1. Add a transaction to the blockchain.
2. Verify the blockchain.
3. View the blockchain.
4. Corrupt the chain.
5. Hide the curruption by recomputing hashes.
6. Exit
```

### Operation Names

The operation names remain unchanged from Task 1.

| Menu Option | Operation String |
| ----------- | ---------------- |
| 0           | `status`         |
| 1           | `add`            |
| 2           | `verify`         |
| 3           | `view`           |
| 4           | `corrupt`        |
| 5           | `repair`         |
| 6           | Exit the client  |

Use the exact operation strings shown above.

Menu option 6 terminates the client program without terminating the server.

### Server Console Output Requirements

For each well-formed request, the server must display:

1. The incoming JSON request.
2. The client's public key values, `e` and `n`.
3. Whether authentication succeeded.
4. The outgoing JSON response.
5. The number of blocks on the blockchain.

Example:

```text
Blockchain server running on port 7777
We have a visitor
{"operation":"add","index":-1,"difficulty":"2","data":"Test transaction","clientID":"...","publicKeyE":"65537","publicKeyN":"...","signature":"..."}
Client Public Key (e): 65537
Client Public Key (n): ...
Signature verified: true
{"status":"success","message":"Total execution time to add this block was 25 milliseconds","data":"","executionTime":25}
Number of Blocks on Chain == 2
```

For an invalid client ID or signature, the server should display:

```text
Signature verified: false
{"status":"error","message":"Error in request","data":"","executionTime":0}
Number of Blocks on Chain == 2
```

The number of blocks must remain unchanged when a request is rejected.

Requests with missing fields may be rejected before signature verification can occur.

### Running Task 2

Open your `Project3_Task2` directory in Visual Studio Code.

Open two separate terminals.

#### Terminal 1 — Start the Server

Run:

```bash
python VerifyingServerTCP.py
```

Expected output:

```text
Blockchain server running on port 7777
```

Leave the server running.

#### Terminal 2 — Start the Client

Run:

```bash
python SigningClientTCP.py
```

You may also explicitly specify the server hostname:

```bash
python SigningClientTCP.py localhost
```

The client will generate a new RSA key pair, display the client ID, and present the blockchain menu.

### Example Client Interaction

#### View Initial Blockchain Status

Select menu option `0`.

Example output:

```text
Current size of chain: 1
Difficulty of most recent block: 2
Total difficulty for all blocks: 2
Experimented with 2,000,000 hashes.
Approximate hashes per second on this machine: 2330875
Expected total hashes required for the whole chain: 256.000000
Nonce for most recent block: 99
Chain hash: 00ABE05FB2BE7CEE0FFC9EB04F8C5428521C725DDCDA76F0FC2F2205454479E0
```

Your actual hash rate, nonce, and chain hash will vary.

#### Add Transactions

Select menu option `1` and enter a difficulty of `4`.

Add the following three transactions:

```text
Alice pays Bob 100 DSCoin
Bob pays Carol 20 DSCoin
Carol pays Donna 10 DSCoin
```

Each transaction must be submitted separately.

Example interaction:

```text
1
Enter difficulty > 1
4
Enter transaction
Alice pays Bob 100 DSCoin
Total execution time to add this block was 100 milliseconds
```

After adding all three transactions, select menu option `0`.

The blockchain should contain four blocks, including the genesis block.

Expected status values:

| Field                           | Expected Value     |
| ------------------------------- | ------------------ |
| Current size of chain           | 4                  |
| Difficulty of most recent block | 4                  |
| Total difficulty for all blocks | 14                 |
| Experimented hashes             | 2,000,000          |
| Expected total hashes           | 196864.000000      |
| Chain hash                      | Begins with `0000` |

#### Verify the Blockchain

Select menu option `2`.

Example output:

```text
Verifying entire chain
Chain verification: TRUE
Total execution time required to verify the chain was 0 milliseconds
```

#### View the Blockchain

Select menu option `3`.

The response must contain a JSON object with the following two top-level fields:

```text
ds_chain
chainHash
```

Each block in `ds_chain` must contain:

```text
index
timestamp
Tx
PrevHash
nonce
difficulty
```

The field names are case-sensitive.

The `ds_chain` array must contain all blocks in their correct order.

#### Corrupt the Blockchain

Select menu option `4`.

Enter block ID `2` and replace its transaction data with:

```text
Bob pays Tony 30 DSCoin
```

Example output:

```text
Block 2 now holds Bob pays Tony 30 DSCoin
```

Select menu option `2` to verify the blockchain.

Example output:

```text
Verifying entire chain
Chain verification: FALSE
Improper hash on node 2 Does not begin with 0000
Total execution time required to verify the chain was 0 milliseconds
```

The exact validation error may vary depending on the resulting block hash.

Notice that the server may successfully authenticate the request to corrupt the blockchain, even though the blockchain subsequently becomes invalid.

RSA authentication and blockchain integrity verification are separate operations.

#### Repair the Blockchain

Select menu option `5`.

Example output:

```text
Repairing the entire chain
Total execution time required to repair the chain was 149 milliseconds
```

Select menu option `2` again.

Expected output:

```text
Verifying entire chain
Chain verification: TRUE
Total execution time required to verify the chain was 0 milliseconds
```

Select menu option `3` to inspect the repaired blockchain.

The modified transaction must remain in Block 2. Repairing the blockchain restores its cryptographic consistency by recomputing hashes and proof of work; it does not restore the original transaction data.

#### Exit and Restart the Client

Select menu option `6` to exit the client.

Do not stop the server.

Restart the client:

```bash
python SigningClientTCP.py
```

The client must generate a new RSA key pair and a different client ID.

Select menu options `0`, `2`, and `3`.

Confirm that the existing blockchain remains available and that the newly authenticated client can successfully interact with it.

### Testing

Before submitting your assignment, test both valid and invalid authentication requests.

The server must exhibit the following behavior:

| Test                                  | Expected Result                       |
| ------------------------------------- | ------------------------------------- |
| Valid client ID and valid signature   | Request accepted                      |
| Invalid client ID and valid signature | Request rejected                      |
| Valid client ID and invalid signature | Request rejected                      |
| Transaction modified after signing    | Request rejected                      |
| Missing client ID                     | Request rejected                      |
| Missing public exponent               | Request rejected                      |
| Missing public modulus                | Request rejected                      |
| Missing signature                     | Request rejected                      |
| Unsigned Task 1 request               | Request rejected                      |
| Valid request after rejected requests | Request accepted                      |
| Client restart with new RSA keys      | Existing blockchain remains available |

Verify that rejected requests do not change the blockchain size, transaction data, nonce values, or chain hash.

You may use a separate Python TCP client to construct and transmit test requests directly to your server.

The server must not depend on receiving requests exclusively from your interactive signing client.

Automated grading may start your server independently, generate its own RSA keys, transmit correctly and incorrectly signed requests, and verify the resulting JSON responses.

### Python Documentation Requirements

Document your modules, classes, methods, and functions using Python docstrings.

Include meaningful descriptions of parameters, return values, and expected behavior.

Use Python type annotations where appropriate.

Include your name and email address in your source file documentation.

You can inspect your documentation using the following commands:

```bash
python -m pydoc Block
python -m pydoc BlockChain
python -m pydoc RequestMessage
python -m pydoc ResponseMessage
python -m pydoc SigningClientTCP
python -m pydoc VerifyingServerTCP
```

To generate HTML documentation, use:

```bash
python -m pydoc -w Block
python -m pydoc -w BlockChain
python -m pydoc -w RequestMessage
python -m pydoc -w ResponseMessage
python -m pydoc -w SigningClientTCP
python -m pydoc -w VerifyingServerTCP
```

These commands generate HTML documentation from your Python source files and docstrings.

Refer to the published Task 2 API documentation for the expected programming interfaces.

### Common Mistakes to Avoid

- Computing the client ID using the first 20 bytes instead of the last 20 bytes of the SHA-256 hash.
- Concatenating `e` and `n` using integer addition rather than string concatenation.
- Using different encodings on the client and server.
- Converting the SHA-256 hash into a negative integer.
- Signing the entire serialized JSON object instead of the required request values.
- Including authentication fields in the message to be signed.
- Generating a new RSA key pair for every request rather than once per client execution.
- Transmitting the private key to the server.
- Performing blockchain operations before authenticating the request.
- Checking the digital signature without checking the client ID.
- Checking the client ID without verifying the digital signature.
- Allowing rejected requests to modify the blockchain.
- Terminating the server when the client exits.
- Creating a new blockchain for every client connection.
- Using incorrect JSON field names or operation names.
- Using HTTP or REST instead of TCP sockets.
- Omitting the required server console output.
- Returning a nested JSON object instead of a JSON string in the response `data` field.

### Grading Rubric (Things We Are Looking For)

- All messages are digitally signed by the client and verified by the server.
- The JSON message being sent to the server is well designed and is represented in `RequestMessage.py`.
- The JSON message being sent from the server to the client is well designed and is represented in `ResponseMessage.py`.
- Separation of concerns is well implemented using a proxy design.


### Submission Checklist

Submit your work to Gradescope under **Project 3 Task 2**.

Submit the following six Python files with the exact filenames shown below:

-  `Block.py`
-  `BlockChain.py`
-  `RequestMessage.py`
-  `ResponseMessage.py`
-  `SigningClientTCP.py`
-  `VerifyingServerTCP.py`

Before submitting, confirm that:

-  All six Python files are included.
-  The server listens on port `7777`.
-  The client generates and displays RSA keys and a client ID at startup.
-  All blockchain requests are digitally signed.
-  The server verifies the client ID and digital signature.
-  Invalid requests return `Error in request`.
-  Rejected requests do not modify the blockchain.
-  All six blockchain operation names match the required strings.
-  The JSON request and response formats match the required structures.
-  The server displays incoming requests, public keys, verification results, outgoing responses, and blockchain size.
-  The server continues running across client restarts.
-  Your Python source code contains appropriate docstrings and comments.
-  Your implementation has been tested successfully.

Submit six individual Python source files. Do not submit a ZIP archive, virtual environment, backup files, generated HTML documentation, or additional testing files.

Good luck!

