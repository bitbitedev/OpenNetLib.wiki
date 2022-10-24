# Clientside dataflow

> A brief explanation of way, data travels through the client.

After [creating a client](https://github.com/bitbitedev/OpenNetLib/wiki/Creating-a-Client) and letting it connect to a server, the IOHandler starts taking hand. The IOHandler is responsible for reading data from aswell as sending data to the server. I will divide this into two segments for easier explanation and understanding. 

## Outgoing traffic (Sending data)
Whenever you call `client.send(byte[] data);`, the passed data gets fed into the [DataPreProcessor](https://github.com/bitbitedev/OpenNetLib/wiki/DataPreProcessors) which will pass it through the processing-layers (if applicable) and based on them transformes the data (or simply passes the data through if no processing layers are present). After that, the data gets passed into the [IOHandler](https://github.com/bitbitedev/OpenNetLib/wiki/IOHandlers), which finally sends the data to the server. This may look complicated and overengineered for now, but if you follow the wiki a little deeper down the rabbit hole, you will see that this allows for some pretty cool stuff, like for example encryption or data compression.

## Understanding the incoming traffic (Receiving data)
Whenever the server sends data to the client, the data basically goes the opposite way of sending: 
the [IOHandler](https://github.com/bitbitedev/OpenNetLib/IOHandlers) reads it and passes it to the `client.preprocessReceivedData(byte[] data);` method, which in turn utilizes the [DataPreProcessor](https://github.com/bitbitedev/OpenNetLib/wiki/DataPreProcessors), which does basically the same as with the outgoing traffic, if preprocessing layers are defined, otherwise it passes the data unaffected to the `client.processReceivedData(byte[] data);` method, where you can do whatever you like with it. Again, seems a little overengineered for now, but bear with me on the following chapters.