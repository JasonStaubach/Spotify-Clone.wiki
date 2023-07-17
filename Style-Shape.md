```
entities: {
 users: {
  3: {
    profile: {
     id: 1,
     name: 'Jared',
     likedSongs: [
      5,3,5634,2342,123,1267,56,12
     ],
     favoritedSongs: [
      412,345,23,123
     ]
    }
  }
 }
 songs: {
  id: 34,
  name: 'Kiss From a Rose',
  authorId: 35,
  songFile: 'url-goes-here',
  albumId: 59 (optional)
 }
 artists: {
  id: 35,
  name: "Seal",
  description: "wrote kiss from a rose"
 }
 playlists: {
  id: 234,
  ownerId: 3-1,
  name: "test playlist"
  songIds : [
   54, 234,12,1
  ],
  public: true
  }
 albums: {
  id: 59,
  artistId: 35,
  name: "Seal 2"
 } 
}
```
