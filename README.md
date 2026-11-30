# Project-3-Python
95-702 Distributed Systems for ISM — Project 3: Blockchain and Signatures (Python)

## Task 0 — API Documentation

The following Python API documentation describes
the classes, constructors, methods, parameters,
and return types required for Task 0.

- [Project 3 API Documentation Overview](https://cmu-heinz-95702.github.io/Project-3-Python/)
- [Block Class Documentation](https://cmu-heinz-95702.github.io/Project-3-Python/Block.html)
- [BlockChain Class Documentation](https://cmu-heinz-95702.github.io/Project-3-Python/BlockChain.html)

Students should refer to these documents when
implementing the required blockchain classes.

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

- [ ] Start the server and client.
- [ ] View the initial blockchain status.
- [ ] Add the three specified difficulty-4 transactions.
- [ ] Confirm the blockchain contains four blocks.
- [ ] Verify the blockchain.
- [ ] View the blockchain JSON.
- [ ] Corrupt block 2.
- [ ] Confirm verification returns FALSE.
- [ ] Repair the blockchain.
- [ ] Confirm verification returns TRUE.
- [ ] Inspect the repaired blockchain JSON.
- [ ] Exit the client without stopping the server.
- [ ] Restart the client and confirm blockchain state is preserved.
- [ ] Verify all server-side JSON logging.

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

- [ ] All six required Python files are included.
- [ ] The server uses TCP port 7777.
- [ ] JSON requests and responses use the correct field names.
- [ ] All six blockchain operations work correctly.
- [ ] Blockchain corruption is detected.
- [ ] Blockchain repair works correctly.
- [ ] Blockchain state persists after client disconnection.
- [ ] Server-side logging is present.
- [ ] Code is documented using Python docstrings.
- [ ] No prohibited frameworks or third-party networking libraries are used.

Good luck!****
