This part defines a class which implements the I2C interface between your microcontroller and the PN7150. For I2C, the PN7150 is always the slave, the microcontroller is the master. On top of the standard I2C signals (SDA, SCL), the PN7150 requires two extra general purpose I/O signals:

IRQ : (output from the PN7150, input to the MCU) By driving this pin High, the PN7150 indicates that is has data to be read.
VEN : (output from MCU, input to the PN7150) Driving VEN low and then back high, makes the PN7150 perform a reset, so you need this to properly reset the PN7150.
You need to create one, global object instance of this class, eg.

Electroniccats_PN7150 nfc(PN7150_IRQ, PN7150_VEN, PN7150_ADDR);    // creates a global NFC device interface object, attached to pins 7 (IRQ) and 8 (VEN) and using the default I2C address 0x28

  if (!setupOK){
    setupOK = nfc.ConfigMode(mode);                   //Set up the configuration mode
    if (!setupOK) setupOK = nfc.StartDiscovery(mode); //NCI Discovery mode
  }

initialize the extra pins IRQ and VEN, perform a PN7150 Reset and initialize the I2C