Instructions for querying Youtube API:

To acquire an API from Google, follow the link and click on "Use Google APIs":
https://console.developers.google.com/start

Create a new project and enable the Youtube Data API v3 and Youtube Analytics API.  Folow the "Credentials" link, click on "Create Credentials" and create an API Key.  Indicate that a "Server Key" is to be created.


For making HTTP requests:
Use the base url and append the appropriate parameters to have the indicated information included in the response body.

Sample link url: https://www.youtube.com/watch?v=FzRH3iTsPrk

Base URL (for requests):  https://www.googleapis.com/youtube/v3/videos

To make a request for data on the sample url, replace <id> and <key> with the appropriate parameters:

https://www.googleapis.com/youtube/v3/videos?part=snippet,statistics,player&id=<id>&key=<key>

Params:

id === FzRH3iTsPrk

key === API key provided by Google

The parameters following "part" indicate what data will be included in the response body

snippet - includes thumbnails for video
statistics - includes view and like count
player - includes html for iframe player embedding