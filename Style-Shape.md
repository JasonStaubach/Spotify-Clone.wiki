```
entities: {
 users: {
  3: {
    profile: {
     id: 1,
     name: 'Jared',
     favoritedSongs: [
      412,345,23,123
     ],
     listenedSongs: [
      2345,234,12,65,236,23,23,23,23,23,56,234,234
     ],
     followers: [
      34,23,1
     ],
     following: [
      54,2,125,23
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
  followers: [
   34535,21345,23,123,324,234,2,2234
  ]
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
 songLikes: {
  1:{
   id: 1,
   userId: 3-1,
   songId: 34
  }
 }
}
```
