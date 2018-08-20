Video.js is a web video player built from the ground up for an HTML5 world. It supports HTML5 and Flash video, as well as YouTube and Vimeo (through plugins). It supports video playback on desktops and mobile devices.

# NodeJS installation

Installing Node.js via package manager

        curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -
        sudo apt-get install -y nodejs


### Videojs installation

Install via npm
For more advanced workflows, installing via npm is recommended

$ npm install video.js

or

bower install video.js

source: https://videojs.com/getting-started/

###  Install Overlayloading

To apply overlay loading animations
npm install gasparesganga-jquery-loading-overlay

Bower
bower install gasparesganga-jquery-loading-overlay

source: https://gasparesganga.com/labs/jquery-loading-overlay/

###  jQuery CDN
If you don't want to download and host jQuery yourself, you can include it from a CDN (Content Delivery Network).

Both Google and Microsoft host jQuery.

To use jQuery from Google or Microsoft, use one of the following:

Google CDN:
<head>
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.3.1/jquery.min.js"></script>
</head>
source: https://www.w3schools.com/jquery/jquery_get_started.asp

###  java script code:

In script tag, using js script linking api endpoint and displaying current playtime of the video.

### body tag:

Links all the requirement files to the HTML
     <link href="/path/node_modules/video.js/dist/video-js.css" rel="stylesheet" type="text/css">
    <!-- video.js must be in the <head> for older IEs to work. -->
    <script src="/path/node_modules/video.js/dist/video.js"></script>

    <!-- Unless using the CDN hosted version, update the URL to the Flash SWF -->

    <script>
        videojs.options.flash.swf = "../dist/video-js.swf";
    </script>
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.10.2/jquery.min.js"></script>
    <script src="/path/bower_components/gasparesganga-jquery-loading-overlay/dist/loadingoverlay.js"></script>
    <script src="/path/videojs/bower_components/gasparesganga-jqu

AJax call:
displaying Json data - 

https://dzone.com/articles/style-or-format-json-data-in-jquery
https://www.w3schools.com/js/tryit.asp?filename=tryjson_stringify_date
