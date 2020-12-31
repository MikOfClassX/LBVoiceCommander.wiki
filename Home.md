# LBVoiceCommander app - (c) ClassX Development
## Making a simple LiveBoard Voice Commander using AppInventor

_The aim of the app is to let users control the ClassX LiveBoard® contents with simple voice commands. Apart from being perfectly working and stable, this app is basically a tutorial in order teach users how-to create advanced control applications for LiveBoard by means of AppInventor® in conjuction with ClassX LBControl TCP/IP protocol._

### **REQUIREMENTS**
* LiveBoard station
* LBControl documentation (ask for the free SDK from ClassX Support !)
* AppInventor (http://appinventor.mit.edu/)
* Local Area Network (LAN)
* Android smartphone or tablet
* Imagination !

### **SOURCE BLOCKS**

### **Remote connection with LiveBoard using the [TCP/IP Extension](https://community.appinventor.mit.edu/t/tcp-ip-extension/7142)**

We use the "Connect" button as toggle-button: 
* 0: connect to LiveBoard setting the IP address and port specified by the user calling **connect** procedure.
* 1: disconnect from LiveBoard calling **disconnect** procedure.

The TCP/IP extension has 2 events: 	

* **DataReceived**: here we receive the response from LiveBoard
 
		When receiving:

			"Welcome to LiveBoard remote control\n" (means we have successfully connected):
				> log "Connected" message to the console
				> update GUI
							
			"Ok\n" (means that the request was served successfully): 
				> log message to the console
				> update the status label with a green led
							
			"Error .." (means there is an error somewhere after issuing a protocol command): 
				> update the status label with a red led
				> request to LB the error message related to the error code 
				> log the error message to the console. i.e. Error 3001: content not found

* **RemoteConnectionClosed**: called when LiveBoard closed the connection

		> update GUI 

***

### **Using the SpeechRecognizer AI compoment to create LBControl commands for LiveBoard**
	
The AppInventor SpeechRecognizer converts from speech to text. It has 2 events:
		
- **BeforeGettingText**

		> we display "speaking.." message to the console
				
- **AfterGettingText**

		> we convert the voice text into LBControl command and we send it to LB by calling the **computeVoiceText** procedure

***

### **Console messages**

Log all messages to the console calling **log** procedure giving the message string and true to indicate that this is a LB reply message

***

### **Procedures**

- storeCredential [address][port]:
	
		keep the connection parameters persistent

- connect: 

		connect LBVoiceCommander app to LiveBoard

- disconnect: 

		disconnect LBVoiceCommander app from LiveBoard
- sendCommand [command]: 

		send the LBControl command to LiveBoard
- computeVoiceText [voiceTxt]: 

		parse the voice text into LBControl command and send it by calling sendCommand procedure
- getContentName: 

		return the content name from voice command
			<= PLAY LOGO
			=>"LOGO"
- log <message><isReply>: 

		log the given string to the console and speak the reply messages (via TextToSpeech AI component) if the user enabled the "Text to speech" flag
		
		