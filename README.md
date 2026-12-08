# SideProject-Spotify-With-LineBot

A LINE bot that controls Spotify playback and looks up song information.

How it works:
1. Register a LINE bot and add it as a friend.
2. Log a Spotify Premium account in to the server (tokens are stored in MongoDB).
3. The user sends a message to the LINE bot, which forwards it to the server.
4. The server queries the Spotify API with the message.
5. Spotify returns the result to the server.
6. The server sends the result back to the LINE bot.
7. The LINE bot replies to the user.

Built with:
1. Fastify server hosted on Vercel
2. MongoDB for storage
3. LINE Bot SDK

TODO:

1. [ ] create a playlist
2. [X] add song to playlist
3. [ ] advance: add song to selected playlist (mongoDb need to store playlist id)
4. [ ] delete song from playlist
5. [ ] delete playlist
6. [ ] play playlist
7. [ ] pause playlist
8. [ ] resume playlist
9. [ ] skip song
