* Download SMLoadr-linux-x64
* Unzip and place in folder
* Open Linux Shell in folder (shift+right click)
* type `sudo chmod +x SMLoadr-linux-x64`
* type `./SMLoadr-linux-x64`
* Set up SMLoadr (ARL cookie, quality, download mode ALL etc)
* CTRL + C to quit SMLoadr
* Download lidarr-download-automation.bash
* Set up config file and remove ".sample" from the extension.

* mode=wanted <br>
wantedalbumsamount=10 <br>
lidarr URL/API <br>
directories (Note that if any Linux Shell maps your physical drives in `/mnt/`, so if your download location is `C:\Music` your bash location would be `/mnt/c/Music`<br>
* Run bash ./lidarr-download-automation.bash in Linux Shell