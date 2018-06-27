HeaterMeter Protocols
=====================

The Arduino-based HeaterMeter and Raspberry Pi-based LinkMeter communicate via a simple plaintext serial protocol over GPIO pins.  

## HeaterMeter to linkmeterd
The HeaterMeter outputs sentences resembling GPS NMEA over the serial line. 

**`$HMAL`**

**Description:** A space-delimited list of analog pin reading ranges, calculated by subtracting the lowest reading from the highest for each pin, represented as a single byte. 

**Example:**

```$HMAR f c c```

---

**`$HMAR`**

**Description:** A space-delimited list of analog pin reading ranges, calculated by subtracting the lowest reading from the highest for each pin, represented as a single byte. 

**Example:**

```$HMAR f c c```

---


linkmeterd (running on the Pi) receives this output and relays it to a UNIX socket (`/var/run/linkmeter.sock`) after serializing it into JSON.


### linkmeterd to HeaterMeter

linkmeterd has its own simple protocol that it speaks to HeaterMeter over the same serial line


