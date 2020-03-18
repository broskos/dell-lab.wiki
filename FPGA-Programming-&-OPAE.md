Today we have to run the fpga tools from a live cd.  for today this is primarily to program the FGPA cards with the correct firmware and bitstreams.  The Altiostar vRAN solution for 4g uses the internal Intel FPGA SDK from RC5_6.

Our current build of the live cd with the RC5_6 OPAE is here (internal only):
https://app.box.com/folder/106367575090

look for the ISO file.

Use virtual media to boot the server to the iso file.  Log in as Root with no password.

To check the firmware and bitstream run:

fpgainfo fme

The bitstream ID we are looking for is: 0x2230120056D577

If the card(s) need to be updated:
- unzip the fpga zip file in /root
- navigate inside the fpga folder and then to the sw folder
- yum localupdate opae-super*

confirm the install when prompted and wait, this can take 30 minutes before it provides feedback.
The super rsu package actually does the firmware flash and bistream update.  

Once the rpm install is complete, power off the server, reboot back to the live cd and run fpgainfo fme to confirm the bistream.
