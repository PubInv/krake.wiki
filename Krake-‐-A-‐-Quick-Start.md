
### 1. Power on Krake
Connect a suitable power supply as specified in the [user manual](https://docs.google.com/document/d/1qrhc7Yi6PFmagl4gnvSoc0T4vC_uqu-NLrmWMKFnwA0/edit).
Check that the display turns on.

### 2. Configure Wi-Fi
Follow the user manual to enter Wi-Fi setup mode.

- Connect your computer or phone to Krake’s setup network, typically `KRAKE_X`.
- Open a web browser and enter `http://192.168.4.1`.
- Enter your local Wi-Fi network credentials and save the configuration.
- Reconnect your computer or phone to your local network.

### 3. Configure MQTT
Using the configuration interface provided by your firmware version:

- Enter the MQTT broker address and port.
- Enter authentication details if your broker requires them.
- Set the alarm topic that Krake should subscribe to.
- Save the settings and check Krake’s connection status.

The sending application and Krake must use the same broker and alarm topic.

### 4. Send a test alarm
Use an MQTT client to publish a supported GPAP alarm message to the configured topic.
Follow the [GPAP documentation](https://github.com/PubInv/gpap) for the message format.

Check that Krake:
- Displays the expected alarm message.
- Activates the expected LED indication.
- Plays the configured alarm audio.

### 5. Test mute
Press the mute button and verify that the audio pauses.
Check the mute indication and confirm that audio resumes according to the configured timeout.

### Need help?
See the [user manual](https://docs.google.com/document/d/1qrhc7Yi6PFmagl4gnvSoc0T4vC_uqu-NLrmWMKFnwA0/edit) and [assembly and testing instructions](https://github.com/PubInv/krake/wiki/Krake-Test-and-Assembly-Procedure-Document).

> Setup screens and available controls may vary by firmware version. Verify these steps on the target device before publishing this quick start.