# BE-Mesh ESP32
## Usage Guide
### What you need
The project relies on the **ExpressIf ESP toolchain**. You can follow their installation guide [here](https://docs.espressif.com/projects/esp-idf/en/stable/get-started/index.html)

### Cloning the repo
First step is to clone the repository in the home directory, or inside your default workspace directory

    git clone https://github.com/BE-Mesh/esp32-ble-mesh.git

### Building
In order to build the project, we need to launch `idf.py build` routine inside the project directory.

__In Linux Terminal__

    cd esp32-ble-mesh/
    idf.py build

### Flashing Firmware
If the build was succesful, you should see on the terminal the following text

    Project build complete. To flash, run this command:
    ../../esp/esp-idf/components/esptool_py/esptool/esptool.py -p (PORT) -b 460800 --after hard_reset 
    write_flash --flash_mode dio --flash_size detect --flash_freq 40m 0x1000 build/bootloader/bootloader.bin 0x8000
    build/partition_table/partition-table.bin 0x10000 build/esp32_ble_mesh.bin
    or run 'idf.py -p (PORT) flash'

Usually the ESP gets mapped by a Linux OS into the /dev/ttyUSB0 port, therefore the next command you should type is the following

  idf.py -p /dev/ttyUSB0 flash

You should see the script trying to connect with the ESP32 module.
###

