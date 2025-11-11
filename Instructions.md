🧹 Here's some tidier instructions! 🐄

> [!warning]
> The instructions will assume the latest development version available, some features might not be present in the prebuilt binaries!

# Setting up the program

## Theme
Download the `notitg-party` repository as a `.zip`, or use `git clone` to create a local copy to your computer.

Copy the `theme/` folder into your NotITG's `Themes/` folder, preferably renaming it to something more descriptive, like `simply-party`.

Then, you can either switch to the theme using Simply Love's `Select Theme` option, or by editing `Data/GamePrefs.ini`.

> [!note]
> If your default Simply Love theme folder isn't named `simply-love-notitg`, go into this theme's `metrics.ini` and replace `Global.FallbackTheme` to your Simply Love folder name.
> ```ini
> # notitg-party/theme/metrics.ini
> [Global]
> FallbackTheme=simply-love-notitg # Change this one
> ```

## Server
Either download a build from [the releases page](https://github.com/Jaezmien/notitg-party/releases), or [build it yourself](https://github.com/Jaezmien/notitg-party/blob/main/Makefile) (follow the [README](https://github.com/Jaezmien/notitg-party/blob/main/README.md)).

Open up a terminal, navigate to the directory where the server binary is located, and run the binary.
```console
; # Linux
; If you're using a pre-built binary
$ ./server-linux-amd64
; If you're running it from source
$ go run .
```
```cmd
rem # Windows
rem If you're using a pre-built binary
C:\Users\user\Desktop> server-windows-amd64.exe
rem If you're running it from source
C:\Users\user\Desktop> go run .
```

> [!note]
> By default, the server runs at port `8080`. If you want to change the port, use the `--port` flag.
> ```console
> ; Run on port 9000 instead.
> $ ./server-linux-amd64 --port 9000
> ```

If you want others to connect to your server, you can:
1. Use your local IP (if playing on a local network)
2. Use a tunneling service
   - Cloudflare Tunnels (`cloudflared tunnel --url localhost:8080`)
   - ngrok
3. Use port forwarding with a static IP (unsafe)

## Client
Same preparation as [setting up the server](#server-setup), either build the binary or download it from the releases page.

NotITG multiplayer works by having the clients match their song hashes against the host's version of the file. The client will create a hash using the following:
- The `.sm` file
- All `.lua`, `.xml`, and `.ini` files

> [!note]
> If all goes well, the name of the pack/song folder will not matter much.

If your directory doesn't have a `cache.db`, running the program will immediately prompt you for your NotITG `Songs/` directory. If you have a folder/file that you don't want to be cached (thus, the client will not acknowledge it), the program will create a `blacklist.ini` and wait for your input before scanning the song folder.

Now, you can start running the client.
```console
$ sudo ./client-linux-amd64 --server="http://your.server:8080"
; example: Cloudflared Tunnel
$ sudo ./client-linux-amd64 --server="https://four-random-words-here.trycloudflare.com"
```

> [!note]
> This command will scan for every single process, and try to find NotITG by **matching against the default filename**.
> If this program could not find NotITG (or your NotITG filename is different), use the `--deep` flag to force the program to scan against memory values, or `--pid` to directly indicate the program's process id.

> [!warning]
> In Linux, `sudo` is required for reading/writing memory. Make sure you trust the server you're connecting to.

You should see a `client is ready!` message pop up on the console. And if NotITG is running, you should see a `Client has connected!` message show up briefly.

Congratulations! NotITG Party is now successfully running. 🎉

# Playing a Match

In the Main Menu, you should notice a new option have replace Edit Mode: `Lobby`. Select this option to switch to the lobby screen.

## Lobby
This screen displays the current available rooms, and allow you to create your own room. To navigate, use `UP` and `DOWN` to highlight your selection, and `START` to select.

## Room
Once in a room, you can see the room's title, and the room's id on the top right corner.

If you're the creator of a room, you're automatically set the `Host`. If the `Host` leaves a room, a random player is selected to be the next host, or the room is disbanded.

The `Host` can select a song by pressing `START`, and navigating the song select wheel as normal.

Once a song has been picked, all players can press `UP` to get ready for the match. Once every player is ready (or the only ones not ready are players without the song), the `Host` can press `START` again to start the match.

> [!note]
> If the motions, or song preview is annoying you, you can disable it within the `Options > Party Options` menu.

## Gameplay
Once in-game, the current player leaderboard is shown on the top edge of the screen. The current user is indicated by the `Green` color, and the player with the `Gold` color (typically on the left-most side) is the current highest scoring player.

> [!note]
> The leaderboard can be disabled, or moved to the bottom of the screen within the `Options > Party Options` menu.

## Evaluation
Once all players are finished can the evaluation screen be fully shown.

The players are listed on the right side of the screen, and the current highlighted player's scores are shown on the left side. You can scroll on the list by pressing `UP` or `DOWN`.

If you are currently highlighting your own score, you can view your offset plot by pressing `LEFT` or `RIGHT`.

Press `START` to return to the room.