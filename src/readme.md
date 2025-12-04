# Instant Messenger Project

A real-time instant messaging application with file transfer capabilities, built using Java and TCP sockets.

## Features

✅ **User Authentication** - Secure login with username/password  
✅ **Real-time Messaging** - Send instant messages to online users  
✅ **Status Updates** - Set your status (Online, Away, Busy, Offline)  
✅ **File Transfer** - Send files of any type to other users  
✅ **Presence Notifications** - See who's online and their status  
✅ **Modern GUI** - User-friendly Swing interface  
✅ **Multi-user Support** - Server handles multiple concurrent connections  

## Project Structure

```
instant-messenger/
├── ImprovedServer.java      # Server implementation with error handling
├── ClientGUI.java           # GUI client with Swing interface
├── Client.java              # Console-based client (backup)
├── Server.java              # Original server (backup)
├── protocol/                # Packet-based protocol (alternative implementation)
│   ├── Method.java
│   ├── Packet.java
│   ├── PacketMalformedException.java
│   └── PacketTest.java
├── DEPLOYMENT_GUIDE.md      # Complete setup instructions for demo
└── README.md                # This file
```

## Quick Start

### Requirements
- Java JDK 11 or higher
- All devices must be on the same network for multi-device demo

### Running the Server

```bash
# Compile
javac ImprovedServer.java

# Run (default port 6789)
java ImprovedServer

# Or specify custom port
java ImprovedServer 8080
```

### Running the Client

```bash
# Compile
javac ClientGUI.java

# Run
java ClientGUI
```

A login window will appear. Enter:
- **Server Host:** Server's IP address (or `localhost` for local testing)
- **Server Port:** `6789` (or custom port if changed)
- **Username:** One of the registered users
- **Password:** Corresponding password

### Demo Users

| Username | Password   |
|----------|------------|
| alice    | alice123   |
| bob      | bob123     |
| leysha   | strongpass |

## Using the Application

### Sending Messages
1. Select a recipient from the "Send to:" dropdown
2. Type your message in the text field
3. Press Enter or click "Send Message"

### Changing Status
1. Use the status dropdown in the top-right corner
2. Select: Online, Away, Busy, or Offline
3. All connected users will see your status update

### Sending Files
1. Select a recipient
2. Click "Send File"
3. Choose a file from your computer
4. The recipient will receive a prompt to accept/reject
5. Accepted files are saved in the `downloads/` folder

## Architecture

### Communication Protocol

The application uses a simple text-based protocol over TCP:

**Authentication:**
```
Client → Server: AUTH <username> <password>
Server → Client: AUTH_OK or AUTH_FAIL <reason>
```

**Messaging:**
```
Client → Server: MSG <recipient> <message>
Server → Recipient: MSG_FROM <sender> <message>
Server → Client: MSG_SENT <recipient>
```

**Status Updates:**
```
Client → Server: STATUS <Online|Away|Busy|Offline>
Server → All: PRESENCE <user1:status1>,<user2:status2>,...
```

**File Transfer:**
```
Client → Server: FILE <recipient> <filename> <size>
Server → Recipient: FILE_FROM <sender> <filename> <size>
[Binary data transfer]
Server → Client: FILE_SENT <recipient> <filename>
```

### Server Design

- **Multi-threaded:** Each client connection runs in a separate thread
- **Concurrent Collections:** Thread-safe storage of online users
- **Error Handling:** Comprehensive error checking and recovery
- **Logging:** All server activities are logged with timestamps

### Client Design (GUI)

- **Swing GUI:** Modern, responsive interface
- **Event-Driven:** Asynchronous message receiving
- **Thread Safety:** UI updates handled on EDT
- **File Management:** Automatic downloads folder creation

## For the Demo

See **[DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md)** for complete instructions on:
- Setting up 3 laptops (1 server, 2 clients)
- Network configuration
- Demo script and timing
- Troubleshooting common issues
- Backup plans

## Implementation Details

### Key Technologies
- **Java Sockets:** TCP/IP communication
- **Java Swing:** GUI components
- **Multi-threading:** Concurrent client handling
- **IO Streams:** Both text and binary data transfer

### Security Considerations
- Passwords transmitted in plaintext (use TLS in production)
- No encryption on messages or files (add encryption in production)
- Hardcoded user database (use a real database in production)

### Scalability Improvements for Production
- Use thread pools instead of creating threads per client
- Implement a proper database for users and message history
- Add message persistence and offline message delivery
- Implement connection pooling
- Add load balancing for multiple servers
- Use WebSockets or protocols like XMPP for better scalability

## Testing

### Local Testing
1. Run the server: `java ImprovedServer`
2. Run multiple clients on the same machine
3. Use `localhost` as the server host
4. Login as different users in each client

### Network Testing
1. Find server's IP address: `ipconfig` (Windows) or `ifconfig` (Mac/Linux)
2. Run server on one computer
3. Run clients on other computers on same network
4. Use server's IP address in client login

## Troubleshooting

### Connection Issues
- Ensure all devices are on the same WiFi network
- Check firewall settings (may need to allow Java)
- Verify server is running and showing "Listening on port: 6789"
- Try using IP address instead of hostname

### Port Already in Use
- Another application is using port 6789
- Kill the existing process or use a different port
- Run server with custom port: `java ImprovedServer 8080`

### GUI Doesn't Appear
- Check Java version: `java -version` (needs 11+)
- Ensure JavaFX/Swing is available in your JDK
- Run from command line to see error messages

## Extending the Project

### Possible Enhancements
- [ ] Add group chat functionality
- [ ] Implement message history/persistence
- [ ] Add user registration (not just hardcoded)
- [ ] Encrypt messages and files
- [ ] Add typing indicators
- [ ] Implement voice/video calls
- [ ] Add emojis and rich text formatting
- [ ] Create mobile client (Android/iOS)
- [ ] Add message read receipts
- [ ] Implement user blocking

## Credits

This project was developed as an educational demonstration of:
- Client-server architecture
- Network programming with sockets
- Multi-threaded applications
- GUI development with Swing
- Protocol design

## License

This is an educational project. Feel free to use and modify for learning purposes.

---

**For presentation day, make sure to:**
1. Test everything the day before
2. Have all 3 laptops charged
3. Arrive early to set up network
4. Keep the deployment guide handy
5. Have fun! 🚀
