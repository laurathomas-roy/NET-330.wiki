### [How to reset a Cisco Router Password](https://www.cisco.com/c/en/us/support/docs/routers/1700-series-modular-access-routers/22187-pswdrec-1700.html)

    Have Putty or some other terminal program running on port connected to the router console cable
    As router starts to boot send a break signal (Ctrl-Break on Putty)
    This should put the router in ROMMON mode. 
    Type confreg 0x2142  This sets a bit in the router to bypass the startup configuration
    Type reset to reboot the router. 
    Respond no to all startup questions
    Type enable  to get into privileged mode
    Get the startup configuration into memory: copy startup-config running-config
    Enter configuration mode by typing: configure terminal
    Set a password by typing enable secret aSecretPassword
    Put the configuration register back to boot from startup: config-register 0x2102
    Save your password: copy running-config starup-config
    You can now reboot or restart your router.

### Reset Startup to default

    From putty press ctrl-break while router stats booting
    at rommon prompt type confreg 0x2142
    at rommon prompt type reset to restart the router
    When the router offers to go through setup type no
    at Router> prompt type enable to enter the privileged enable mode.
    at Router# prompt type copy running-config startup-config
    at Router# prompt type config t
    at the config prompt type config-register 0x2102
    type exit to leave config mode
    type write memory to create a configuration
    type reload to reload

### [Reset Cisco 3750 Password](https://www.cisco.com/c/en/us/support/docs/switches/catalyst-2950-series-switches/12040-pswdrec-2900xl.html)
1. configure terminal

Attach a terminal or PC with terminal emulation (for example, Hyper Terminal) to the console port of the switch.

Use these terminal settings:

    Bits per second (baud): 9600

    Data bits: 8

    Parity: None

    Stop bits: 1

    Flow Control: Xon/Xoff

2. Unplug Switch Power
3. Hold down the mode button located on the left side of the front panel, while you reconnect the power cable to the switch.
4. Release the Mode button after approximately 15 seconds when the SYST LED turns solid green. When you release the Mode button, the SYST LED blinks green.