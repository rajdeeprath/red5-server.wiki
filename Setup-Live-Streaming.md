At this stage it's i assumed that you have installed red5 media server on your computer and have it running  successfully.

**In this section we will see how to quickly setup live streaming using red5 media server.**

======

Before we begin the exercise, let us try to understand the components of live streaming before actually using it.

Live streaming involves capturing live audio and/or video feed from your camera and/or microphone device(s), encoding the raw feed into a common standard format (using a software and/or hardware) that the media server protocol agree upon and transmitting it to the media server. The media server then relays the same stream viewers who receive the stream and view it. To be able to view the stream the viewer side software and/or hardware must be able to decode the initially encoded stream.

====

#### COMPONENTS OF LIVE STREAMING


* Broadcaster entity / user - Broadcaster
* Broadcasting software / hardware to encode the stream into a supported format - Adobe flash media live encoder
* Media server endpoint to receive and relay stream - Red5 media server (**live** application)
* Subscriber entity / user - Subscriber
* Subscribing software / hardware to decode the stream and render it on screen - Adobe Flash player

[BROADCAST + SUBSCRIBE DIAGRAM]

=====

#### SETTING UP COMPONENTS

=====

##### BROADCASTER SETUP
***

* Download & install “Adobe Flash Media Live Encoder” from adobe’s website via the li9nk below:
	
[http://offers.adobe.com/en/na/leap/landings/fmle3.html](http://offers.adobe.com/en/na/leap/landings/fmle3.html)


* Make sure your red5 media server is started & running. Ensure that your personal firewall does not block port 1935 which is the primary RTMP port used by red5.


* If you are running Red5 using the archive or if you used windows installer to install red5, you automatically procured the server side applications. These applications can be found in {red5_home}/webapps/ directory. For our setup we will be using the application called “live”. A detailed overview of red5 server side application will be provided later. For now you just need to know that a red5 server application is a unique point in the red5 media server where a user connects.


* On flash media live encoder enter the following url in FMS Url text field  :
rtmp://localhost/live


* Then enter the following in the Stream text field :  
demo


* Press the connect button to connect to the media server endpoint. Once connected the button label changes to “disconnect”


* Press the Start button to start broadcasting to the server. Once publishing starts you will be able to see the same in flash media live encoder log window.


This concludes the broadcast process. Now you are successfully publishing a stream called “demo” to your media server endpoint “rtmp://localhost/live“. Flash media live encoder is the encoding software which captures raw data from your camera and/or microphone device(s) and encodes them into a single stream called demo using industry standard codecs.  

**Next we'll set up the subscribe process and see how to consume the broadcasted stream.**

====


##### SUBSCRIBER SETUP
***

* Ensure that you have the latest flash plugin installed on your system. To check for flash player or download visit this url: https://get.adobe.com/flashplayer/


* Once flash player is installed we shall load a sample flash based video player to view the stream. To do so launch a new browser instance and visit the following url:

[https://rajdeeprath.github.io/red5-server/player/](https://rajdeeprath.github.io/red5-server/player/)


* Configure the settings as shown in the image below. Note the src flashvars value.


* Hit the “Preview and generate button” to generate the sample player.


* Click the play button to start subscribing to the stream. 


You should now be able to view the live stream feed that you are broadcasting from adobe flash media live encoder. The player we used is a open sourced sample player. When deploying your streaming setup, you can use an existing player such as jwplayer of flowplayer or this sample player (adobe strobe media playback).

The flash plugin decodes the stream received from red5 media server and delegates the video player to render the stream (audio  + video) on your system.

====

**Note: When using Red5pro you can target mobile devices using HTML5 standard video tag for browser or use a platform specific SDK (IOS and android) for application based deployment.**