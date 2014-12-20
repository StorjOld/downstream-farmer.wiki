This FAQ will be populated with questions (and associated answers/solutions/advice) that arise during the course of testing with Group A.

## How do I install and use Downstream Farmer?

Downstream-farmer can be installed on Windows, OSX and Ubuntu:

### Windows

1. Download the latest release of downstream-farmer [here](https://github.com/Storj/downstream-farmer/releases/download/v0.1.4-alpha/win-downstream.zip).

2. Unzip the file.

3. The uncompressed directory should contain a `downstream.exe` file and a directory `data` which contains an `identities.json` file.

4. You will need to created a signed message in order to prove that you own the SJCX address you would like to farm with. To do this, open your favorite wallet software (e.g. Counterwallet, Electrum, and Multibit), and sign a message of your choice. For instance, on Counterwallet, perform the following steps:

    a. test

### Ubuntu

To install on Ubuntu, run the following commands to install dependencies and the farmer.

    $ sudo apt-get install python-dev libcrypto++-dev libgmp-dev git python-pip
    $ pip install --process-dependency-links downstream-farmer

It is recommended to install `downstream-farmer` inside a virtual environment to prevent conflicts with your system's Python or packages.