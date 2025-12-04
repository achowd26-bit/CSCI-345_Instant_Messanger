# Instant Messenger - 3-Laptop Demo Deployment Guide

## Overview
This guide will help you set up and run a live demonstration of the Instant Messenger application using 3 laptops:
- **1 Server Laptop** - Runs `ImprovedServer.java`
- **2 Client Laptops** - Each runs `ClientGUI.java`

---

## Pre-Demo Checklist

### All 3 Laptops
- [ ] Java JDK 11 or higher installed
- [ ] All laptops connected to the **same WiFi network**
- [ ] Firewall allows Java applications (or temporarily disabled)
- [ ] All code files copied to each laptop

### Files Needed
- `ImprovedServer.java` (server laptop only)
- `ClientGUI.java` (all client laptops)
- `Client.java` (backup console client, optional)

---

## Step 1: Prepare the Server Laptop

### 1.1 Find the Server's IP Address

**On Windows:**
```cmd
ipconfig
```
Look for "IPv4 Address" under your WiFi adapter (e.g., `192.168.1.100`)

**On macOS/Linux:**
```bash
ifconfig
```
Look for `inet` under your WiFi interface (e.g., `en0` or `wlan0`)

**Example output:**
```
IPv4 Address: 192.168.1.100
```
**✏️ Write this IP address down - you'll need it for the clients!**

### 1.2 Compile the Server
```bash
javac ImprovedServer.java
```

### 1.3 Run the Server
```bash
java ImprovedServer
```

**Expected output:**
```
===========================================
    Instant Messenger Server Started
===========================================
Listening on port: 6789
Local IP: 192.168.1.100
Registered users: [alice, bob, leysha]
===========================================
```

**✓ Keep this terminal window open during the demo!**

---

## Step 2: Prepare the Client Laptops

### 2.1 Compile the Client GUI
On **both** client laptops:
```bash
javac ClientGUI.java
```

### 2.2 Run the Client GUI
On **both** client laptops:
```bash
java ClientGUI
```

A login window will appear.

---

## Step 3: Login from Client Laptops

### Client Laptop #1 (Alice)
1. In the login dialog, enter:
   - **Server Host:** `192.168.1.100` (use the server's IP from Step 1.1)
   - **Server Port:** `6789`
   - **Username:** `alice`
   - **Password:** `alice123`
2. Click **Login**

### Client Laptop #2 (Bob)
1. In the login dialog, enter:
   - **Server Host:** `192.168.1.100` (same server IP)
   - **Server Port:** `6789`
   - **Username:** `bob`
   - **Password:** `bob123`
2. Click **Login**

**✓ Both clients should now be connected!**

---

## Step 4: Demo Features

### Feature 1: Send Messages
1. On Alice's laptop:
   - Select **bob (Online)** from the "Send to:" dropdown
   - Type a message: "Hello Bob!"
   - Click **Send Message** or press Enter
2. Bob's laptop should receive the message instantly

### Feature 2: Change Status
1. On Bob's laptop:
   - Change status dropdown from "Online" to "Away"
2. Alice's laptop should see: "👥 Online users: bob (Away)"

### Feature 3: File Transfer
1. On Alice's laptop:
   - Select **bob (Away)** from the dropdown
   - Click **Send File**
   - Choose any file (e.g., an image or PDF)
   - Click Open
2. Bob's laptop will show a prompt to accept the file
3. Click "Yes" to accept
4. File will be saved in the `downloads/` folder

### Feature 4: Multiple Clients Status
1. Watch the server terminal - it shows all activity:
   - Logins/logouts
   - Messages sent
   - File transfers
   - Status changes

---

## Step 5: Demo Script (Recommended Flow)

### Introduction (30 seconds)
> "We've built an Instant Messenger that allows real-time text messaging and file sharing. It uses TCP sockets and a client-server architecture."

### Show Server (30 seconds)
1. Show the server laptop terminal
2. Point out: "This server is running on port 6789 and has authenticated both users"

### Demo Messaging (1 minute)
1. Alice sends: "Hey Bob, can you review the project?"
2. Bob responds: "Sure! Let me check it."
3. Show both screens to the audience

### Demo Status Feature (30 seconds)
1. Bob changes status to "Busy"
2. Show Alice's screen updating to show Bob's status

### Demo File Transfer (1.5 minutes)
1. Alice: "Let me send you the project files"
2. Alice sends a file (pre-selected on desktop for quick access)
3. Bob accepts the file
4. Show the file appearing in Bob's downloads folder

### Conclusion (30 seconds)
> "The system supports authentication, real-time messaging, status updates, and file transfers. The server logs all activity and can handle multiple concurrent users."

**Total Time: ~4 minutes**

---

## Troubleshooting Guide

### Problem: "Connection timeout" or "Connection refused"

**Solutions:**
1. **Check firewall:**
   - Windows: Open "Windows Defender Firewall" → "Allow an app" → Allow Java
   - macOS: System Preferences → Security & Privacy → Firewall → Add Java
   
2. **Verify same network:**
   - All laptops must be on the same WiFi network
   - Check WiFi name on all devices

3. **Double-check IP address:**
   - Run `ipconfig` or `ifconfig` again on server
   - Make sure clients are using the correct IP

4. **Check server is running:**
   - Server terminal should show "Listening on port: 6789"
   - If not, restart the server

### Problem: "User already logged in"

**Solution:**
- Restart the server to clear all sessions
- Don't try to login with the same username twice

### Problem: File transfer fails

**Solution:**
- Make sure the file isn't too large (100 MB limit)
- Check that both users are still connected
- Try a smaller file first

### Problem: GUI doesn't appear

**Solution:**
- Check Java version: `java -version` (needs Java 11+)
- Make sure you compiled: `javac ClientGUI.java`
- Try running from command line to see error messages

---

## Available User Accounts

The server has 3 hardcoded accounts:

| Username | Password |
|----------|----------|
| alice    | alice123 |
| bob      | bob123   |
| leysha   | strongpass |

You can have a third person login as "leysha" if needed!

---

## Network Configuration Details

### Default Configuration
- **Port:** 6789
- **Protocol:** TCP
- **Network:** Same WiFi/LAN required

### Using a Different Port
If port 6789 is blocked, you can change it:

**Server:**
```bash
java ImprovedServer 8080
```

**Client:** Enter `8080` in the "Server Port" field when logging in.

### Testing Locally (Same Laptop)
For testing on a single laptop:
- **Server Host:** `localhost` or `127.0.0.1`
- Run multiple client instances

---

## Quick Reference Card (Print This!)

```
┌─────────────────────────────────────────────┐
│         INSTANT MESSENGER DEMO              │
├─────────────────────────────────────────────┤
│ SERVER LAPTOP                               │
│ 1. Get IP: ipconfig / ifconfig              │
│ 2. Run: java ImprovedServer                 │
│ 3. Note IP: 192.168.1._____                 │
├─────────────────────────────────────────────┤
│ CLIENT LAPTOPS                              │
│ 1. Run: java ClientGUI                      │
│ 2. Login as:                                │
│    - Alice: alice123                        │
│    - Bob: bob123                            │
│ 3. Enter server IP from step 3 above        │
├─────────────────────────────────────────────┤
│ DEMO FLOW                                   │
│ 1. Send messages between Alice & Bob        │
│ 2. Change status (Online/Away/Busy)         │
│ 3. Transfer a file                          │
│ 4. Show server logs                         │
└─────────────────────────────────────────────┘
```

---

## Day-Before Checklist

- [ ] Test all 3 laptops individually
- [ ] Do a full run-through with all 3 laptops connected
- [ ] Prepare a sample file to send (save on desktop for quick access)
- [ ] Print the Quick Reference Card
- [ ] Charge all laptops fully
- [ ] Have backup: USB drive with all .java files

---

## Backup Plan

If WiFi fails during demo:

### Option 1: Hotspot
1. Create a mobile hotspot from one laptop or phone
2. Connect all 3 laptops to this hotspot
3. Find the hotspot's IP and use it as server address

### Option 2: Local Demo
1. Run server and both clients on the same laptop
2. Use `localhost` as server address
3. Show multiple windows side-by-side

---

## Good Luck! 🚀

**Questions during demo?**
- "How does authentication work?" → Server checks username/password against hardcoded database
- "How does file transfer work?" → Binary data streams over the same TCP connection
- "Could this scale?" → Yes, with a database, thread pools, and load balancing

**Remember:** Confidence is key! If something goes wrong, calmly explain what happened and use the backup plan.
