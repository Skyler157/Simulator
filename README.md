# USSD Simulator

A web-based USSD (Unstructured Supplementary Service Data) simulator for testing USSD applications. This simulator provides a phone-like interface that allows testers to interact with USSD services without needing a real mobile device or carrier connection.

## What is USSD?

USSD (Unstructured Supplementary Service Data) is a protocol used by mobile network operators to communicate with their services in real-time. It's commonly used for:
- Mobile banking
- Balance inquiries
- Airtime purchases
- Menu-based services

## Prerequisites

Before using the simulator, you need:

1. **A running USSD backend API** that handles USSD requests
2. **Web browser** (Chrome, Firefox, Safari, or Edge)


## Quick Start

1. **Open the simulator**: Open `simulator.html` in your web browser

2. **Configure settings** (left panel):
   - **Phone Number**: Enter any test phone number (e.g., `+254700000000`)
   - **Session ID**: Leave empty to auto-generate, or enter a custom session ID
   - **Endpoint URL**: Enter your backend API URL (e.g., `http://localhost:3000`)

3. **Start testing**:
   - Click the **Send** button (or press Enter) to initiate the USSD session
   - The first request is sent with empty input to start the session
   - Read the menu on the phone screen
   - Type your response and click **Send**
   - Continue navigating until the session ends (response starts with `END`)

## How to Connect to Your USSD System

### Step 1: Set Up Your Backend API

Your USSD system must expose an HTTP API that the simulator can communicate with. The API should follow this pattern:

```
Base URL: http://YOUR_SERVER:PORT

```

### Step 2: Configure the Simulator

In the left panel of the simulator, fill in:

| Setting | Example Value | Description |
|---------|--------------|-------------|
| Phone Number | `+254700000001` | Any test number your backend accepts |
| Session ID | *(leave empty)* | Auto-generates a unique session |
| Endpoint URL | `http://localhost:3000` | Your backend server address |

### Step 3: Test the Connection

1. Make sure your backend API is running
2. Enter the Endpoint URL in the simulator
3. Enter a Phone Number
4. Click **Send**

The simulator will send a request to your API. If successful, you'll see the USSD menu on the phone screen.

### Example Connection Scenarios

#### Connecting to Local Backend
```
Endpoint URL: http://localhost:3000
```
Your backend is running on your machine at port 3000.

#### Connecting to Remote Server
```
Endpoint URL: https://ussd.yourcompany.com
```
Your backend is hosted on a remote server (HTTPS recommended).

#### Connecting to Docker Container
```
Endpoint URL: http://localhost:8080
```
Your backend is running in a Docker container mapped to port 8080.

### Network Requirements

- Your browser must be able to reach the Endpoint URL
- If testing locally, use `localhost` or `127.0.0.1`
- For remote servers, ensure firewall allows incoming connections
- For HTTPS, ensure valid SSL certificate (or browser may block requests)

## User Interface Guide

### Left Panel - Settings

| Field | Description | Required |
|-------|-------------|----------|
| Phone Number | Test phone number for the USSD session | Yes |
| Session ID | Unique session identifier (auto-generated if empty) | No |
| Endpoint URL | Base URL of your USSD backend API | Yes |

### Phone Screen

| Element | Description |
|---------|-------------|
| Header | Shows "USSD Simulator" |
| Output Area | Displays USSD menu responses and messages |
| Input Field | Enter your menu selection or response |
| Send Button | Submit your input to continue the session |

## Example Testing Flow

### 1. Configure the Simulator

```
Phone Number:   +254700000001
Session ID:     (leave empty - auto-generated)
Endpoint URL:   http://localhost:3000
```

### 2. Initiate Session

Click **Send** with an empty input field. The simulator sends:
```
GET /api/ussd/254700000001/{sessionId}/270
```

Expected response from API:
```
Welcome to Mobile Banking
1. Check Balance
2. Send Money
3. Buy Airtime
4. Exit
```

### 3. Select an Option

Type `1` in the input field and click **Send**. The simulator sends:
```
GET /api/ussd/254700000001/{sessionId}/270/1
```

Expected response:
```
CON Your balance is KES 10,000.00
CON 1. Back to Main Menu
CON 2. Exit
```

### 4. Continue or End

- Continue navigating by typing menu numbers
- Session ends when response starts with `END`

## Testing Tips

### 1. Start Fresh Sessions
- Clear the Session ID field to generate a new session for each test
- Each new session starts with an empty input

### 2. Test Different Phone Numbers
- Use different phone numbers to test various user scenarios
- The phone number is passed to your backend for user identification

### 3. Handle Network Errors
- If you see "Error contacting backend", check:
  - Is your backend API running?
  - Is the Endpoint URL correct?
  - Is there a CORS issue?

### 4. Debug Your API
- Open browser developer tools (F12) → Network tab
- See exact requests being made
- Check console for error messages

## Common Issues

| Issue | Solution |
|-------|----------|
| "Enter phone number and endpoint first!" | Fill in both Phone Number and Endpoint URL fields |
| "Error contacting backend" | Verify API is running and URL is correct |
| CORS errors | Configure your backend to allow requests from the simulator's origin |
| Empty response | Check your backend API response format |

## API Response Format Examples

### Continue Session (Menu)
```
CON Welcome to our service
CON 1. Option One
CON 2. Option Two
CON 3. Option Three
```

### End Session
```
END Thank you for using our service. Goodbye!
```

### Single Line Response
```
CON Your request is being processed...
```

## Security Considerations

When testing in production or shared environments:

1. **Validate phone numbers** on your backend
2. **Implement session timeouts** to prevent orphaned sessions
3. **Use HTTPS** for production deployments
4. **Add authentication** if required by your application

## License

This USSD Simulator is provided for testing purposes.