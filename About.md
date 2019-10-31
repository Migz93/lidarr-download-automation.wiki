Bash script to download your artists that have been added to Lidarr using SMLoadr or d-fi. <br>

The script communicates with Lidarr over it's API to find get a list of your Artists/Albums, using this data it then searches Deezer for a matching Artist/Album and downloads what it finds. <br>

This script runs externally to Lidarr and isn't added anywhere to Lidarr, instead you add Lidarrs info to the config file and run this script directly. <br>

By default this script will use d-fi and will automatically download the d-fi binary file if SMloadr is not found. If you wish to use the SMLoadr binary then you will need to manually download the binary and place it within the ScriptDir.