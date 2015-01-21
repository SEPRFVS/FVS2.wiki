# Locating the Station Editor
The Station Editor is used to adjust the stations and connections on the game map.  It is found in the scripts folder with the name stationMapper.htm.  It will run in any modern web browser, but Chrome is recommended.  It will run as a local file.

# Loading the Station Map
For security reasons you must select the station file before the page can read it in.  Press browse and open taxe/core/assets/stations.json.  Then select Load and the stations will appear on screen.

# Modifying Stations
Clicking on a station (red) or junction (blue) will bring up an options menu.  You can then change between station and junction, delete the station, move the station or make a connection.  To add a new station, select the Add button at the top of the screen, name the station and then place the station.

# Modifying Connections
To add a connection, click on a station and then choose the Make Connection button.  Click on the destination station and a line will be drawn between the two stations.  Clicking on a connection will allow that connection to be deleted.

# Saving changes
Pressing the save button will download a copy of stations.json to your default downloads location.  You should then copy this file to taxe/core/assets/stations.json.  You will need to refresh your project if using Eclipse before the changes are applied.