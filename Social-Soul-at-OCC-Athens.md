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

The audio for Social Soul comes from 4 client machines.

- Client 0 outputs the 90 second long soundtrack as stereo audio. Each channel is doubled using a splitter, and plugged into one channel of both mixers.
- Client 1 outputs text to speech into channel 2 of the mixer on the left.
- Client 2 outputs text to speech into channel 1 of the mixer on the left.
- Client 3 outputs text to speech into channel 1 of the mixer on the right.

All clients should be set to maximum volume, and should be set to output audio over their headphone output rather than over HDMI output.

It's very important that the hub doesn't accidentally bump into the lower audio amplifier, because it can press buttons and disable the audio. If there are changes to the configuration on the amplifiers it's possible to factory reset them.

# iPad Guided Access