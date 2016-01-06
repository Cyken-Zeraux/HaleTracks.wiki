Installation:

For those not familiar with PHP, or atleast not modern PHP, the HT webscript depends upon 'Symfony', a package manager. Google can help you on how to install that.

- Extract webscript folder to a web server directory
- open a command line. CMD for windows, Terminal for linux, etc.
- "cd yourwebdirectory"
- "composer update"

All dependencies have now been downloaded, now we configure HaleTracks.
Configuration
The HT webscript only requires a few variables to be configured.
These assumptions are made: The TF2 gameservers public IP is unique and consistent. A URL can be used as well to identify the server.

Open up 'config.php'


```

$serverkeys = array (
	"127.0.0.1" => "123ABC",
	"localhost" => "123ABC"
);

$database = array (
	"apiuser" 	=> "wliupls",
	"apikey" 	=> "v1isbestff2",
	"username" 	=> "saxtonhale",
	"url" 		=> "saxtonhale.cloudant.com",
	"database" 	=> "haletracks"
);

```
Multiple servers can be added to the 'serverkeys' array, allowing any number of servers
to upload their data, which this webscript is fully made for.

This is used to access a couchDB database such as Cloudant.






Operation

The 'uploader.php' script is used to take in round data from a TF2 server. The server is authenticated, the JSON data is verified against a schema, and it is then stored within a directory. Each stored file will contain a maximum of 150 rounds. When that many rounds is reached, the 

