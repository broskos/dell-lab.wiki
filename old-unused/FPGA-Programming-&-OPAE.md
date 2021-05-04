Today we have to run the fpga tools (OPAE) from a live cd.  Currently this is primarily to program the FGPA cards with the correct firmware and bitstream.  The Altiostar vRAN solution for 4g uses the internal Intel OPAE SDK from RC5_6.  The sdk file name is: N3000_pac_2x1x25g_rc5-6.zip

Our current build of the live cd with the RC5_6 OPAE is here (internal only):
https://app.box.com/folder/106367575090

look for the ISO file.

Use virtual media to boot the server to the ISO file.  Log in as Root with no password.

To check the firmware and bitstream run:

fpgainfo fme

The bitstream ID we are looking for is: 0x2230120056D577

If the card(s) need to be updated:
- unzip the fpga zip file in /root
- navigate inside the fpga folder and then to the sw folder
- yum localupdate opae-super*

confirm the install when prompted and wait, this can take 30 minutes before it provides feedback.
The super rsu package installation performs the firmware flash and bistream update.  

Once the rpm install is complete, power off the server, power back on and boot back to the liveCD and run:
fpgainfo fme 

to confirm the bistream.  
