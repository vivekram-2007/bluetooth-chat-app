# BluetoothChat

An offline Android app that lets two nearby phones exchange text messages over Bluetooth, with no internet, server or account.

## Features

- Two-way text messaging
- Finds paired phones and scans for nearby ones
- Live status: Listening, Searching, Connecting, Connected, Disconnected
- Disconnect and reconnect
- Typing indicator
- Runtime Bluetooth permissions, including Android 12+

## Tech

Java, Android Studio, Gradle, Android Bluetooth APIs. Minimum SDK: API 24 (Android 7.0).

## Run it

1. Clone: `git clone https://github.com/vivekram-2007/bluetooth-chat-app.git`
2. Open the folder in Android Studio and let Gradle sync.
3. Run the app on two phones with Bluetooth turned on, and allow the permissions.
4. On one phone, tap **Devices** and pick the other. The other phone must have the app open and be paired or visible to nearby devices.

## How it works

- Uses Bluetooth Classic (RFCOMM), which gives a simple two-way stream.
- One phone listens with a `BluetoothServerSocket`; the other connects using the same UUID.
- `accept()`, `connect()` and `read()` run on background threads so the UI stays responsive.
- Listening starts when the app opens and pauses while you search.
- The typing indicator sends a reserved marker over the same socket, throttled to avoid flooding.

## Testing

Tested on 7+ Android phones from several brands, including Oppo and Vivo.

## Problems solved

- **Socket mismatch:** a secure client and an insecure server failed silently. Both now use insecure RFCOMM.
- **Permission timing:** listening started before permission was granted on fresh installs.
- **Status race:** an old "Disconnected" message overwrote "Searching".
- **Discovery stopping:** scanning ended after about 12 seconds, so it now restarts while the list is open.

## Known limitations

- One-to-one only
- No message history
- No encryption beyond what Bluetooth provides
- No message framing, so fast or long messages may be split or merged

## AI tools

AI tools were used for planning, writing and debugging code. I reviewed and tested the result.
