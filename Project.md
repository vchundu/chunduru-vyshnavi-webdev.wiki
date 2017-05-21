**General Overview**

My project is an application where users can create playlists and other users can suggest songs to be added to playlists. I also want to incorporate music visualization, using the libraries [p5.sound](https://p5js.org/reference/#/libraries/p5.sound) and [d3](https://github.com/d3/d3/wiki/Gallery), into this project in order to make music more visually interesting, as opposed to simply audibly interesting.

**Problem Statement and Solution**

Currently, with Spotify, users can either only view a playlist, or they can directly add music to it if the playlist is collaborative. But there is currently no feature where a user can approve or deny suggestions to their playlist. This would be a useful feature because then a user can get new music for a playlist while still having complete control over it because they are the ones who add music. With the collaborative feature of Spotify, users can add to a playlist, but the original creator might not be happy with the end result, and they have to go through and delete music which is cumbersome. But this way, the user can approve of music before it is added. 

**Libraries**

It will be using this API for Spotify Web, which I found through programmable web [here.](https://www.programmableweb.com/api/spotify-web) [Here](https://github.com/thelinmichael/spotify-web-api-node) is a link to the github of a version of the API that is specific for Node.js. [This](https://github.com/willianjusten/awesome-audio-visualization) is a list of helpful tutorials for music visualization.

**Domain Elements**

This application will have at least these three domain objects: songs, albums, and playlists. A song can be in many albums, and an album has many songs. And a song can be in many playlists, and a playlist has many songs. An album cannot contain a playlist, but a playlist can have the songs from various albums. There potentially might be comments, and a playlist would be able to have many comments.

**Human Users**

These are three potential human users: an administrator, an anonymous user, and a music curator. An administrator will be able to view all of the users of this application and they will be able to create, update and delete users. They will be able to create albums and playlists, which contain songs. A music curator can create playlists, suggest music to already existing playlists, and follow playlists. They will be able to follow other music curators and suggest playlists, albums, and/or songs to them. They also have the ability to do whatever the anonymous user can. The anonymous user can view playlists that were created by music curators and administration, can see what is currently playing, and can search for specific songs and albums. They can look at the profiles of music curators as well.
