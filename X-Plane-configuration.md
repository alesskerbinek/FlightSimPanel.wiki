## X-Plane 11 Configuration

Simulator PC and units have to be connected to the same network. The following considerations have to met for the system to work properly.

### Data output

* Go to settings > Data Output > General Data Output.
* Check the "Network via UDP" checkbox for records according to the unit you're using. You can find the used Data on the specific [unit](Units) page.
* Output rates: UDP rate 20 packets/sec should be fine
* Network configuration: Check the "Send network data output" checkbox and enter broadcast IP Address for your network. The receiving port on the unit is configurable using [Configuration Protocol](Configuration-Protocol) but defaults to 2000.

<img src="https://raw.githubusercontent.com/alesskerbinek/FlightSimPanel/main/Docu/Resource/data-config.PNG" alt="" width="1200" />
