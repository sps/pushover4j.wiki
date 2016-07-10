Emergency Message Handling
-----
Emergency Priority messages can be handled via the [Receipts and Callback API](https://pushover.net/api#receipt) of Pushover
	
#### Status of an Emergency Message
With the receipt token from a [[Response|Response]] the emergency message status can be queried using the Receipt endpoint. 

With a client (likely previously created)

	PushoverClient client = new PushoverRestClient(); 
simply call "Message Receipt" with the API Token and message receipt 
	
	Response resp = client.requestEmergencyReceipt(APP_TOKEN, receipt);
	
and a [[Receipt|Receipt]] will be created with the success or failure of the request.
 
#### Canceling a message early
A message can be canceled to stop the repeated delivery early through the Cancel endpoint. Simply use the client's ```cancelEmergencyMessage(API_TOKEN,Recipt Token)``` call to request the message be stopped. 

With a client

	PushoverClient client = new PushoverRestClient(); 
simply call "Cancel Message" and the emergency message will be halted.

	Response resp = client.cancelEmergencyMessage(APP_TOKEN, receipt);
	
The [[Response|Response]] returned will detail the success or failure of the cancel call. 