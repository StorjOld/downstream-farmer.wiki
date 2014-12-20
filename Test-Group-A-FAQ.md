This FAQ will be populated with questions (and associated answers/solutions/advice) that arise during the course of testing with Group A.

## How do I install and use Downstream Farmer?

Downstream-farmer can be installed on Windows, OSX and Ubuntu:

### Windows

1. Download the latest release of downstream-farmer [here](https://github.com/Storj/downstream-farmer/releases/download/v0.1.4-alpha/win-downstream.zip).

2. Unzip the file.

3. The uncompressed directory should contain a `downstream.exe` file and a directory `data` which contains an `identities.json` file.

4. You will need to created a signed message in order to prove that you own the SJCX address you would like to farm with. To do this, open your favorite wallet software (e.g. Counterwallet, Electrum, and Multibit), and sign a message of your choice. For instance, on Counterwallet, perform the following steps:

    1. In `Address Actions` click `Sign Message`.
       ![step1](https://cloud.githubusercontent.com/assets/7453026/4974733/495ccdc4-6923-11e4-9707-aa4bfadc7a83.png)

    2.  Type a message of your choice and click `Sign`.
      ![step2](https://cloud.githubusercontent.com/assets/7453026/4974738/58874c2a-6923-11e4-89b4-dcd95ca7839c.png)

    3. Then, open `data/identities.json` in your favorite text editor (e.g. Notepad) and copy and paste your Address, the message you typed, and the created signature. Use the JSON format shown, or you will not be able to connect.
     ![step3](https://cloud.githubusercontent.com/assets/7453026/4974749/7e9aea5c-6923-11e4-9244-46777fd43ab7.png)

    4. Save the file.  Now `data/identities.json` contains a signed message proving ownership of your SJCX address.

5. You should now be able to run `downstream.exe` by either double clicking, or running it in a shell.

### Ubuntu

To install on Ubuntu, run the following commands to install dependencies and the farmer.

    $ sudo apt-get install python-dev libcrypto++-dev libgmp-dev git python-pip
    $ pip install --process-dependency-links downstream-farmer

It is recommended to install `downstream-farmer` inside a virtual environment to prevent conflicts with your system's Python or packages.