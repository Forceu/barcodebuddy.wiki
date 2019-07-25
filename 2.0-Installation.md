# Installation

## Prerequisites

You will need a webserver that supports PHP (eg. NGINX, Apache). Also the modules php-sqlite3 and php-curl are required. Tested with PHP7, but it should work with PHP5 as well. Ideally you should own a barcode scanner.

## Setup

Download the project and copy all files into your webserver. Make sure that all permissions are set, so the script can create a database file. For Linux servers, you could execute the command `sudo chown www-data:www-data -R /path/to/the/barcodebuddy/folder` for the folder that you just created.

## Configuration

Open your Grocy website. Click on Settings in the top right corner and then click on "Manage API keys". Click on add and copy the long API key to your clipboard.
Now edit the file "config.php" in the main folder. Change the value of "const API_URL" to your URL of your Grocy instance. Make sure to have the trailing "/api/" at the end. Then change the value of "const APIKEY" to the API you copied to your clipboard.

You can now open Barcode Buddy by visiting your webservers URL.

## Websockets

If you have access to your webservers command line and are a somewhat advanced user, it is recommended to set up the [[websocket server|Installation:-Websockets]].