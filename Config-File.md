Rename or copy the config file to "config" (No file extension). <br>
Below are the default options along with an explanation of what they are.

# Config - Path Configuration
* Directory where the script and executables are stored <br>
`ScriptDir="/script/auto-downloader"` 
* Directory where the logs are stored <br>
`LogDir="/script/auto-downloader/logs"`
* The directory where files will be downloaded to before processing <br>
`DownloadDir="/script/auto-downloader/downloads"`
* Directory that you want to move downloaded files to for processing with other scripts or applications such as Beets <br>
`ExternalProcessDirectory="/script/auto-downloader/import"`
* Set to "True" if you're running Lidarr on windows and this script on subsystem for Linux <br>
`EnableWSLMode="False"`

# Config - Lidarr Configuration
* Set domain or IP to your Lidarr instance including port. If using reverse proxy, do not use a trailing slash. Ensure you specify http/s. <br>
`LidarrUrl="http://127.0.0.1:8686"`
* Lidarr api key <br>
`LidarrApiKey="08d108d108d108d108d108d108d108d1"`
* Log filename <br>
`SentToLidarrLogName="SentToLidarr.log"`

# Config - Download Configurations
* SET TO: MP3_128 or MP3_320 or FLAC - Specifies the initial target download quality <br>
`Quality="MP3_320"`
*  True = ENABLED, Keeps only quality type selected above <br>
`KeepOnly="False"`
* Log filename <br>
`DownloadLogName="download.log"`
* True = ENABLED, Enables duplicate downloading, disabled prevents duplicate downloads between script runs <br>
`ClearDownloadLog="False"`
* Checks Download log before downloading artist/albums to prevent downloading duplicates <br>
`PreviouslyDownloaded="True"`

# Config - Download Post processing Configuration
* Sets the maximum number of threads for multi-threaded operations, setting to "0" will use all available threads! <br>
`Threads="1"`
* Checks FLAC files for errors, and deletes bad files. MP3 are scanned and fixed for errors in the headers (Requires flac and mp3val to be installed) <br>
`Verification="False"`
* Adds Replaygain tags to FLAC files for audio player volume leveling (Requires flac to be installed) <br>
`ReplaygainTagging="False"`
* True = ENABLED, Only converts lossless FLAC files to the requested "ConversionFormat" (see next setting) <br>
`Convert="False"`
* SET TO: OPUS or AAC or MP3 or FLAC or ALAC - converts lossless FLAC files to set format <br>
`ConversionFormat="MP3"`
* SET to desired Linux folder permissions (chmod) <br>
`FolderPermissions="777"`
* SET to desired Linux file permissions (chmod)  <br>
`FilePermissions="666"`

# Config - Script Configuration
* Log filename <br>
`LogName="script.log"`
* Logs any info if an item was skipped <br>
`SkipLogName="skipped.csv"`
* Set to True to delete files and empty folders that cannot be imported by "Lidarr" AppProcess  ".lrc" & ".jpg" files <br>
`CannotImport="False"`
* When set to True, SMLoadr downloads directory contents is purged on initialization <br>
`CleanStart="False"`
* Specify which app to use for processing. ('Lidarr', 'External', 'AllDownloads', "None') <br>
`AppProcess="Lidarr"`
* Timeout for SMLoadr to stop it sticking on a single artist. Valid units of time are 's' for seconds, 'm' for minutes, 'h' for hours or 'd' for days. <br>
`Timeout="5m"`
* Mode to choose what to passthrough to SMLoadr, "wanted" gets only the albums that are marked as monitored in Lidarr, "artist" will just passthrough the artist. (wanted,artist) <br>
`Mode="wanted"`

# AppProcess Descriptions
* `Lidarr` = Send individual notifications to Lidarr to import albums, albums are scanned by Lidarr and if matched, imported
* `External` = Moves downloaded files to a specified directory
* `AllDownloads` = Moves all downloads into the corresponding Lidarr Artist folder and notifies Lidarr to rescan Artist directory (Recommended for "artist" mode and smloadr only)
* `None` = No processing of completed downloads