# Network infrastructure

There are 6 client Mac Minis and 1 server Mac Mini. The clients are numbered from 0 to 5, physically located from bottom to top. The clients have the hostname `socialsoulN.local` where N is a number between 0-5. The server is `socialsoulserver.local` and is located at the top of the rack.

It's possible to connect to any of these computers using Screen Sharing if you are on a Mac on the wired network.

The iPad is also on the same network, using a wireless connection supplied by the server Mac Mini with the SSID `socialsoul`.

# Display mapping

Each client Mac Mini handles two unique outputs. Client 0 handles output 0 and 1, Client 1 handles output 2 and 3, etc. The desktop backgrounds at boot show the hostnames and screen numbers.

- Client 0: 0, 1
- Client 1: 2, 3
- Client 2: 4, 5
- Client 3: 6, 7
- Client 4: 8, 9
- Client 5: 10, 11

These unique outputs are mapped to multiple monitors using the HDMI distribution amplifiers which are also numbered 0-11 from bottom to top of the rack.

# Scheduled Startup and Shutdown

The server is scheduled to boot at 8:50AM every day. Then, all the clients boot at 9:00AM every day. Then, the server and all the clients shutdown at 11:00PM every day.

The distribution amplifiers should be powered on before the clients turn on.

# Manual Startup and Shutdown

To manually start the installation at other times, it's possible to:

1. Turn on all the distribution amplifiers.
2. Turn on the server, and wait 1 minute.
3. Turn on all the clients.
4. Turn on both mixers and audio amplifiers.

# Audio Configuration

The audio for Social Soul comes from 4 client machines (0-3). All clients should be set to maximum volume, and should be set to output audio over their headphone output (they should not be using the HDMI output).

- Client 0 outputs the 90 second long soundtrack as stereo audio. Each channel is doubled using a splitter. The left channel is plugged into channel 2 on the left mixer, the right channel is plugged into channel 2 on the right mixer.
- Client 1 outputs text to speech into the channel 1 (only left input) of the mixer on the left.
- Client 2 outputs text to speech into the channel 1 (only right input) of the mixer on the left.
- Client 3 outputs text to speech into the channel 1 of the right mixer.

On both mixers:

- Channel 1 gain is at 11 o'clock.
- Channel 2 gain is at 10 o'clock.
- All the EQ settings are flat.
- Master level is maximum.
- Cross fader is centered.

On the two audio amplifiers:

- The front should read "AUDIO 1" and "0.0 dB".
- If the front does not read "AUDIO 1", press the input arrows.
- If the front does not read "0.0 dB" move the volume knob on the right.

It's very important that the hub doesn't accidentally bump into the lower audio amplifier, because it can press buttons and disable the audio. If there are other changes to the configuration on the amplifiers not described here, it's possible to factory reset them.

# iPad Guided Access

The iPad is configured to display the Social Soul controller app in "guided access mode", which prevents users from navigating away from the page. 

To exit guided access, press the home button 3 times and enter the iPad password. To resume, press the social soul icon in the dock to open the page, and press the home button 3 times to enter guided access mode.

It is possible that the iPad could lose connection to the server overnight. If you find that the screen says "SORRY, PLEASE TRY AGAIN LATER". Touch the screen once, and the page will reload. If you still see the error message (unlikely), check on the admin page that the server is up, and restart if necessary (see the next section for instructions).

# Admin Panel

The monitor, keyboard, and mouse inside the technical room are connected to the server. There are two useful buttons in red:

- Restart: restarts all the clients, then the server. Restarting can take up to 5 minutes.
- Restart Chrome: kills Chrome on all the clients, then the server. Chrome will automatically restart within 5 seconds of being shut down.

The admin panel also displays the status of the server. If you see "Ready for the next visitor!", all is well. If you see "Not connected to server", click the restart button.