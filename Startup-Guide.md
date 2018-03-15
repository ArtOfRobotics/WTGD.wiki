# Willy startup guide

Welcome to the Willy Startup Guide!
To start Willy The Garbage Disposal Robot, a few steps are required.
Each step is explained in the subchapters.

## Steps
1. **Deploy the brakes**
To start Willy, the brakes need to be deployed. Otherwise Willy will not drive. To deploy the brakes you have to use the lever on the front of the engine. You can check if the brakes are deployed by trying to push Willy and the wheel cant rotate anymore.

2. **Turn the power on**
Willy need power to operate. Make sure the power levers on the side of Willy are both turned on.

3. **Turn the motor controller off**
Willy cannot start the engines when they are turned on. To turn the motor controller off, Use the switch on the bottom of the pc case.

4. **Start Willy by running the startup command**
Willy is now be able to start. You can easly start willy by running our startup script. This script is located in the following folder:
`/home/willy/Documents/WTGD/bin/startup.sh`
This startup script can be run using the following commands:
`cd /home/willy/Documents/WTGD/bin`
`./startup.sh`
Willy will now start the arduino's

5. **Start the Willy Web**
To control Willy manually, you need to start the willy web. To do so, run the following command:
`cd /home/willy/Documents/willyweb`
`sudo dotnet Willy.Web.dll`
The willyweb will now start.
!!IMPORTANT. Do not close the terminals. Otherwise the willyweb will be terminated.

6. **Open the WillyWeb**
To open the Willy Web. Navigate in a browser (Chromme or Firefox) to 192.168.0.100. And login using the credenticals from the data page.

7. **Go to remote control and control Willy**
Navigate in the Willy Web to `Remote Control` and control Willy by using the joystick

