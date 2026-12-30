# Communicating with DOFLinx

Once DOFLinx is running with its initial parameters from the DOFLinx.INI configuration file you may wish to communicate with DOFLinx to adjust how it is running or get information about the running state.

The real-time parameter and commands can be sent to DOFLinx at any time.  They are [detailed here](https://doflinx.github.io/docs/parameters/12_Real_Time_Parameters_and_Commands.html) .  Most of the parameters can also be sent at any time, they are [detailed here](https://doflinx.github.io/docs/parameters/11_The_Parameters.html) .  Parameters that establish fundamental DOFLinx items such as all of the LINK_ and LINK_BUT_ items, or enabling / disabling functions have no effect once DOFLinx is running.

There are two ways to communicate with DOFLinx when it is running.  They are via a named pipe 'DOFLINX' and / or via a TCP socket.  The default TCP port is 8068.  The named pipe 'DOFLINX' is always present when DOFLinx is running.  The TCP port is only established if turned on by having MESSGE_TCP_ENABLED=1 in the DOFLinx.INI file.  The default mesasging TCP port is 8068 but can be changed by optionally including MESSAGE_TCP_PORT=xxxx in the DOFLinx.INI file where xxxx is any valid TCP port.

You can send to the named DOFLINX pipe via any method that supports it, ie a DOS (Windows) / Linux bash script, VBS script (Windows only), a custom program, or you can use the supplied program DOFLinxMsg.  So to turn on the buttons set to light you simply send DOFLinx the command LIGHT_BUTTONS_NOW.  With DOFLinxMsg you would use "DOFLinxMsg LIGHT_BUTTONS_NOW".  To then turn off all outputs you would "DOFLinxMsg OUTPUTS_OFF".  FOr a changed parameter, perhaps to add the Start button to light when sent the previous LIGHT_BUTTONS_NOW command you would send the parameter BUTTONS_LIT_ADDED=BUT_ST.  Using DOFLinxMsg that would be "DOFLinxMsg BUTTONS_LIT_ADDED=BUT_ST"

Communicating with DOFLinx via a TCP socket allows both the afore mentioned commands and parameters as with the DOFLINX named pipe, as well as some bi-directional communication, all using JSon formatted messages.

The JSon message format is based on a header / wrapper and the message itself.

| Name | Description |
| :--- | :--- |
| messageId | A string based ID assigned by the sender that will be returned in any reply sent |
| timestamp	| Date time, now, in local time |
| source | A string containing the source of the message.  Messages from DOFLinx contain "DOFLinx" |
| messageType | A string that is one of the valid message types |
| message |	Based on the message type the message itself |

Valid messageTypes to send to DOFLinx are:
  - information  
  - command  
  - parameter  
  - gamefileexists  

If an invalid message is sent to DOFLinx the response will be a message of messageType "invalidmessage".
~~~
{
  "messageId": "001976774997",
  "timestamp": "21:19:34:996 20-12-2026",
  "source": "DOFLinx",
  "messageType": "invalidmessage",
  "message": {}
}
~~~
An example of the information message is:

Sent to DOFLinx ......
~~~
{
  "messageId": "A-9689",
  "timestamp": "20:38:37:809 20-12-2026",
  "source": "Test Program",
  "messageType": "request",
  "message": {
    "type": "information"
    }
}
~~~

Received from DOFLinx ......
~~~
{
  "messageId": "001974323374",
  "timestamp": "20:38:43:374 20-12-2026",
  "source": "DOFLinx",
  "messageType": "information",
  "message": {
    "replyTo": "A-9689",
    "version": "10.14",
    "commonVersion": "5",
    "keysVersion": "3.1.0.0",
    "mamePluginVersion": "5",
    "mameVersion": "0.290"
    }
}
~~~

Commands and parameter messages do not receive a reply, they are simply processed.  An example of a command is .....
~~~
{
  "messageId": "A-9020",
  "timestamp": "20:39:17:217 20-12-2026",
  "source": "Test Program",
  "messageType": "command",
  "message": {
    "operator": "SHOW_VARIABLES"
    }
}
~~~

The equivalent of this using the named pipe and DOFLinxMsg would be "DOFLinxMsg SHOW_VARIABLES"

A parameter looks like this ......
~~~
{
  "messageId": "A-3425",
  "timestamp": "20:39:33:807 20-12-2026",
  "source": "Test Program",
  "messageType": "parameter",
  "message": {
    "operator": "BUTTON_COLOUR_CHANGE",
    "data": "BUT_ST,Violet"    
    }
}
~~~

The equivalent of this using the named pipe and DOFLinxMsg would be "DOFLinxMsg BUTTON_COLOUR_CHANGE=BUT_ST,Violet"

To enquire if DOFLinx has a table configuration for FX, FX3 or LINX (Pinball FX Midnight and Infected Mushroom Pinball) based emulators, or a game configuration for Mame you would use the gamefileexists message type as per below ......

~~~
{
  "messageId": "A-3677",
  "timestamp": "20:40:00:663 20-12-2026",
  "source": "Test Program",
  "messageType": "request",
  "message": {
    "type": "gamefileexists",
    "gameType": "Mame",
    "rom": "galaga"
    }
}
~~~

~~~
{
  "messageId": "001974404769",
  "timestamp": "20:40:04:769 20-12-2026",
  "source": "DOFLinx",
  "messageType": "gamefileexists",
  "message": {
    "replyTo": "A-3677",
    "exists": true,
    "defaultExists": true
	}
}
~~~



