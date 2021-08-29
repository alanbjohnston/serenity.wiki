Welcome to the Serenity CubeSat telemetry wiki!

Here is information on the Serenity CubeSat built by Teachers in Space: https://teachers-in-space.com/serenity/

Here is information about the launch of Serenity on the Firefly Alpha rocket: https://space.skyrocket.de/doc_lau/firefly.htm

Launch window is currently Thursday September 3 0100 - 0400 UTC and it will be live-streamed by Everyday Astronaut:  https://everydayastronaut.com/flta001-dream-alpha/

SatNOGS observations of Serenity transmissions:

Serenity will transmit on 437.1 MHz in the 70cm amateur radio band.  Here is their IARU coordination information: http://www.amsat.org.uk/iaru/

The signal is digital in AX.25 format at a rate of 4800 bps (4k8).  

To receive Serenity telemetry, you will need:

- An antenna mounted outside with a clear view of the sky, especially to the north or south (probably a directional antenna such as a Yagi)
- A radio or SDR to tune to 437.1 MHz and demodulate as Narrowband FM (NFM or NBFM)
- Packet decoding software to display the contents of each packet.

The simplest antenna/SDR combination is an RTL-SDR USB radio dongle and rabbit ears.  For example this combination which unfortunately isn't available right now: https://www.amazon.com/gp/product/B011HVUEME

The easiest setup is to use a Raspberry Pi (3, 3B, 3B+, 4B all work fine) running Raspberry Pi OS.  You could start with a plain Raspberry Pi and install software such as:

- RTL-SDR drivers 
- SDR software such as CubicSDR or Gqrx
- Packet decoding software such as Direwolf

It is much easier to start with a pre-built image such as the ARISS Radio Pi (https://github.com/alanbjohnston/CubeSatSim/wiki/Radio-Pi) or the RadioPi.club (https://radiopi.club) image.  If not, there are plenty of guides on how to install RTL-SDR, CubicSDR, Gqrx, and Direwolf on a Raspberry Pi that you can Google.

Once you have these applications installed, or if you start with a radio Pi image, the scripts in this repository will configure and connect them together to do the decoding.

For example, the packet.sh script allows you to select a variety of packet sources including:

1. APRS US 2m (144390 kHz)
2. CubeSatSim APRS (434900 kHz)
3. APRS European APRS 2m (144800 kHz)
4. APRS Australian APRS 2m (145175 kHz)
5. APRS on another frequency
6. Serenity CubeSat 4800 bps (437.1 MHz)
7. Test Serenity CubeSat decoding with WAV file

You simply run the script and then type the number for your selection.

Getting the script is easy.  You can do it with just these simple steps. Open a terminal window (a black window) and type:

cd

`wget https://raw.githubusercontent.com/alanbjohnston/serenity/main/packet.sh`

`chmod +x packet.sh`

Now you can run it, and it will automatically download the rest of the files when you run it the first time:

`./packet.sh`

The other way is just to use git to download it. This has the advantage that you will get the complete set of files, including test WAV and IQ files.  Also, you can update the script to the latest version at any time by doing a git pull. Here are the steps:

`sudo apt-get update && sudo apt-get dist-upgrade -y`

`sudo apt-get install -y git`

`git clone http://github.com/alanbjohnston/serenity.git`

`cd serenity`

You are now ready to run the script. Just type:

`./packet.sh`

And then select your number.



