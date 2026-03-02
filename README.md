# Micropayment System

A client-server micropayment system based on SSL/TLS encrypted communication, supporting user registration, login, account queries, and peer-to-peer (P2P) micropayment transactions.

## Project Overview

This project implements a secure micropayment system with the following main features:
- **User Registration**: New users can register accounts and set initial balances
- **User Login**: Registered users can log in to the system
- **Account Query**: Query current balance, online user list, and server public key
- **Micropayment Transactions**: Support peer-to-peer encrypted transactions between users
- **Secure Communication**: All communication is protected with SSL/TLS encryption

## System Architecture

### Server
- Uses a thread pool (ThreadPool) to handle multiple client connections
- Manages user data and transaction records
- Provides SSL/TLS encrypted connections
- Automatically generates digital certificates

### Client
- Establishes SSL/TLS encrypted connections with the server
- Uses fork() to create child processes that listen for P2P connections from other clients
- Supports peer-to-peer transactions with other online users

## System Requirements

### Required Packages
- **Compiler**: GCC/G++ (C++17 support)
- **OpenSSL**: For SSL/TLS encrypted communication
- **pthread**: For multi-threading support (usually built-in on Linux/macOS)

### Installing OpenSSL

#### macOS
```bash
brew install openssl
```

#### Ubuntu/Debian
```bash
sudo apt-get update
sudo apt-get install libssl-dev
```

#### CentOS/RHEL
```bash
sudo yum install openssl-devel
```

## Building

### Using Makefile (Recommended)
```bash
make
```

This compiles both the `client` and `server` executables.

### Manual Compilation

#### Compile Server
```bash
g++ -Wall -Wextra -std=c++17 -o server server.cpp -lssl -lcrypto -pthread
```

#### Compile Client
```bash
g++ -Wall -Wextra -std=c++17 -o client client.cpp -lssl -lcrypto
```

## Usage

### 1. Start the Server

```bash
./server
```

The server will prompt you to enter the listening port:
```
Please enter server's port: 
```

Enter a valid port number (e.g., 8080), and the server will start listening for connections.

### 2. Start the Client

```bash
./client
```

The client will prompt you to enter server information:
```
Wellcome! Please enter server's port number: 
Please enter the IP address(or enter 'localhost' instead): 
```

Enter the server's port number and IP address (or type `localhost` for local connections).

### 3. Client Menu Options

#### Register New Account
Select `1` or `register`:
- Enter username
- Enter initial deposit amount

#### Login
Select `2` or `login`:
- Enter registered username
- Enter client listening port (1025-65535)

After successful login, the system will display:
- Current account balance
- Server public key
- Online user list

#### Post-Login Features

1. **Query Account Info** (`1` or `list`)
   - Display current balance
   - Display server public key
   - Display all online users (including IP and port)

2. **Micropayment Transaction** (`3` or `trans`)
   - Select transaction recipient (from online users)
   - Enter transaction amount (1-100000)
   - System automatically processes the transaction and updates both parties' balances

3. **Exit System** (`2` or `exit`)
   - Logout and close connection

## Communication Protocol

### Message Format

#### Register
```
REGISTER#<username>#<initial_balance>
```

#### Login
```
<username>#<port>
```

#### Query List
```
List
```

#### Transaction
```
<payer>#<amount>#<receiver>&
```

#### Exit
```
Exit
```

### Server Response Codes

- `100 OK`: Registration successful
- `210 FAIL`: Registration failed (username already taken)
- `220 AUTH_FAIL`: Login failed (account not registered or already logged in)

## Security Features

1. **SSL/TLS Encryption**: All communication is encrypted with SSL/TLS
2. **Automatic Certificate Generation**: Server automatically generates self-signed certificates
3. **Certificate Verification**: Both client and server verify each other's certificates
4. **Thread Safety**: Server uses mutex locks to protect shared resources

## Project Structure

```
b11801004_part3/
├── client.cpp          # Client source code
├── server.cpp          # Server source code
├── Makefile            # Build configuration
├── client              # Compiled client executable
├── server              # Compiled server executable
├── 操作說明.pdf        # User manual (PDF)
└── README.md           # This file
```

## Notes

1. **Port Range**: Client listening port must be between 1025-65535
2. **Transaction Limit**: Single transaction amount is limited to 1-100000
3. **Balance Check**: System verifies that the payer has sufficient balance
4. **Duplicate Login**: The same account cannot be logged in from multiple clients simultaneously
5. **Local Testing**: Uses 127.0.0.1 by default for local testing

## Troubleshooting

### Build Error: OpenSSL Not Found
Ensure OpenSSL development packages are installed and verify the compiler can find the relevant headers and libraries.

### Connection Failed
- Confirm the server is running
- Check that the port number is correct
- Verify firewall settings allow the port

### SSL Connection Error
- Verify OpenSSL version compatibility
- Check that certificates are generated correctly

## License

This project is for academic purposes.

## Author

b11801004

## Version

Part 3
