Welcome to the onetrickpony wiki!

# Goal of the project
The goal is to have a podcast app without the hassle of managing podcasts. It's meant to be for podcast newbies to get them to listen to those. You might call it a gateway drug. I call it a one trick pony - only able to support one Podcast.
It's also for me to learn swift and iOS programming. So I try not to include libraries I don't understand, but write the needed functions myself.

## Current status
I'm working currently on the first version of this App. I'm able to download the feed, download the episodes, read the chapters if they are integrated inside the feed according to the podlove simple chapter format. Episodes can be played, the play status is saved and they can be deleted manually.

##Road map
For the first version following features are missing (according to my own ideas):
#V1.0
- automatic deletion of episode files after listening (or after xx MB of files have been downloaded)
- chapters shall be read from mp3 and m4a files and shown within the app
- sleep timer to automatically stop the audio needs to be integrated
- lockscreen and controllcenter controlls need to be finished
- download/cancel/stop button needs to be updated/integrated
- information which element is playing within the list of episodes

#V1.1
- Streaming support
- Integration of push notifications (backend to send push notifications will not be part of this version, shall be handled by third party Wordpress Plugin or other solutions)
- mini player in Episode list
- Force Touch on Episode List to see chapters

#V1.2
- programmatic generation of UI elements to allow easy customization (colors, sizes,…)

#V1.3
- Apple Watch App (might not be needed for the initial goal, but I would like to play around with it)
-- possibility to transfer episodes to the watch storage to be able to listen to the episodes without the phone

##aditional information
The app will be written completely in swift

##licence
The licence information is included in the LICENCE file (hint hint: MIT)