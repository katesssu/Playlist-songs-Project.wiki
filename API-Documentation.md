# API Documentation

## Overview
This document provides detailed information about the Playlist Manager API endpoints and data structures.

## Controllers

### SongAPI
```kotlin
class SongAPI {
    fun addSong(song: Song)
    fun listSongs(): List<Song>
    fun searchByTitle(name: String): String
    fun findSongById(id: Int): Song?
    fun findSongsByArtist(artist: String): List<Song>
}
```

### Methods:
* addSong(song: Song): Adds a new song to the collection
* listSongs(): List<Song>: Returns all songs
* searchByTitle(name: String): String: Searches songs by title
* findSongById(id: Int): Song?: Finds a song by ID (returns null if not found)
* findSongsByArtist(artist: String): List<Song>: Finds all songs by an artist

### PlaylistAPI
``` kotlin
class PlaylistAPI {
    fun addPlaylist(playlist: Playlist)
    fun listPlaylists(): List<Playlist>
    private fun getId(): Int
}
```

### Methods:
* addPlaylist(playlist: Playlist): Adds a new playlist
* listPlaylists(): List<Playlist>: Returns all playlists
* getId(): Int (private): Generates unique IDs for playlists

### PlaylistSongAPI
```kotlin
class PlaylistSongAPI {
    fun addSongToPlaylist(songId: Int, playlistId: Int): Boolean
    fun listSongsInPlaylist(playlistId: Int): List<PlaylistSong>
}
```

### Methods
* addSongToPlaylist(songId: Int, playlistId: Int): Boolean: Associates a song with a playlist
* listSongsInPlaylist(playlistId: Int): List<PlaylistSong>: Gets all songs in a playlist

## Data Models
### Song
```kotlin
data class Song(
    var songId: Int,
    var songName: String,
    var artist: String,
    var duration: String
)
```
### Fields
* songId: Int: Unique identifier
* songName: String: Song title
* artist: String: Artist name
* duration: String: Song duration (format: "MM:SS")

### Playlist
```kotlin
data class Playlist(
    var playlistId: Int,
    var playlistName: String
)
```
### Fields
* playlistId: Int: Unique identifier
* playlistName: String: Playlist name

### PlaylistSong
```kotlin
data class PlaylistSong(
    var songId: Int,
    var playlistId: Int
)
```
### Fields
* songId: Int: Reference to a song
* playlistId: Int: Reference to a playlist

# Usage Examples

## Adding a Song
```kotlin
val songAPI = SongAPI()
val song = Song(0, "Bohemian Rhapsody", "Queen", "5:55")
songAPI.addSong(song)
```
## Creating a Playlist
```kotlin
val playlistAPI = PlaylistAPI()
val playlist = Playlist(0, "Rock Classics")
playlistAPI.addPlaylist(playlist)
```

## Adding Song to Playlist
```kotlin
val playlistSongAPI = PlaylistSongAPI()
playlistSongAPI.addSongToPlaylist(1, 1)  // songId=1, playlistId=1
```










