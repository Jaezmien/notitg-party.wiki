"Short"(<-biggest lie in history) documentation on how to get notITG-party to work in multiplayer to play notITG with EVERYONE!, full guide:
latest version as of writing this guide: a88723f3 (fixed localhost:port (127.0.0.1:port) to be 0.0.0.0:port to make it globally accessible)
(some of this is also written in the README.md file but I will put a full guide to getting it to work here)

> If any questions come up or something does not work as intended, you can always message @ultraameise on Discord, I will reply when I have the time to

1. start by going to https://go.dev/ and downloading a version equal or higher than 1.24.0 and installing it fully (or updating any preexisting version)
2. download and unzip the notitg-party-main folder
3. open the unzipped folder

# SERVER SIDE
Starting off with the server side:
1. open the server folder
2. open the folder in terminal

-> on windows 11: right click and click "Open in Terminal"

-> on windows 10: open cmd and use the command "cd PATH_TO_SERVER_FOLDER" and insert the path to your ...\notitg-party-main\server as the PATH_TO_SERVER_FOLDER placeholder

3. inside the terminal, run the following commands (lines with a $ in front, but run them without the $):

`$ go mod tidy`

`$ go run .`

(if you want to use a different port than the default 8080 port, you can add a --port=YOUR_DESIRED_PORT at the end of the last command, if you do this, also change the port from 8080 to your desired port everywhere in the following)

4. now that the server is set up, set up a port forward to allow others to find your machine on the worldwide web.

This can be done in different ways:
  1. The easy way would be downloading ngrok and using it by setting up a tcp server with the desired port with the command "ngrok tcp 8080"
  2. The more complex way and also less secure but with unlimited data transfer would be going to your routers setting and setting up a port forward using the tcp protocol on your desired port (default 8080)
(or using a third party app that sets up a port forward for you, I personally have no recommendations)

> [!note]
> The way with ngrok gives you a domain looking like tcp://7.tcp.eu.ngrok.io:13554 where you have to strip the "tcp://" part and replace it with "http://", so your domain should now look like http://7.tcp.eu.ngrok.io:13554, which you will need for the client side of the party participants (all people playing together with you)

> [!warning]
> keep in mind that if you only own a free account for ngrok, your data limit will be capped at 2GB tranferred data (haven't tested but this application should be very minimalistic with data consumption)

# CLIENT SIDE
Now that you set up the server side, you need to connect the individual clients to the network, follow these steps:
1. open the client folder
2. open folder in terminal (like above in the server side but this time for the client folder)
3. inside the terminal, run the following commands (lines with a $ in front, but run them without the $):
```bash 
$ go mod tidy
# now you have to scan your song folder, locate your notITG Songs folder (...\notITG\Songs)
$ go run . --hash="Path to your Songs folder"
# (on the first run, you have to run the above command twice as it will first create an empty blacklist.ini file, so you have to run the real hashing sequence after it's creation)
$ go run . --username="Your desired Username" --server="http://your.server:port"
# referring to the example ngrok domain from before, inside the server flag, you would insert "http://7.tcp.eu.ngrok.io:13554", so now the flag looks like --server="http://7.tcp.eu.ngrok.io:13554"
(no worries about the port being different, this is a specific port that was created for you to access the ngrok tunnel, your server is still on the port 8080)
# referring to port forwarding, on the host's computer (the one running the server) go to https://whatismyipaddress.com/ and copy the server's public IPv4 adress. After that, add "http://" in front and ":8080" after your IP address, so the server flag with the IP should look like this (with a different IPv4-Address) --server="http://0.0.0.0:8080"

# refer to the README.md file for the whole list of additional flags, if needed
# Do this for every single client (also the server host, if the computer it runs on, will participate)
```

Also, if you are doing this for the first time, copy the "theme" folder from the "notitg-party-main" folder and copy it into your notITG "Themes" folder and preferably rename it to something like "notITG-party"

---

Now that you are finished with the setup, open your notITG application with the provided theme selected (equipping it should give a lemonade log in the client console, saying "....NotITG has initialized!", instead of it saying that NotITG is still initializing)
go to the lobby tab and enter it, the person who wants to pick the song, that the party will play, should press the button "CREATE ROOM" by just clicking ENTER/START again. It will provide a room name in the top right, where people can join inside of the lobby tab, by selecting the lobby and joining.
Once you got that done, everyone is in, let the owner select a song (that everyone in the party has in their Songs list, else the one without the song (or a different version of it) will be marked reddish orange)
All press the up arrow to mark themselves as ready, the lobby owner presses start and you all have fun :D

---

This guide is written by @ultraameise, thank you! - 🐄