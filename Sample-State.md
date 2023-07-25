```js
{
entities: {
 users: {
  3: {
   userId: 3,
   username: 'familyUsername',
   region: USA,
   profileId: profile-id
  }
 }
 profile: {
     profileId: A, //userId + a char
     name: 'Jared',
     listenedSongId: [
      2345,234,12,65,236,23,23,23,23,23,56,234,234
     ],
     profileImg: 'link-goes-here',
     description: 'hi, im jared'
    }
 songs: {
  id: 34,
  name: 'Kiss From a Rose',
  authorId: 35,
  featuredArtistIds: [
   23,45
  ],
  albumId: 59,
  releaseDate: 'July 15th, 1994',
  tags: [
   soul, 1990s, pop, wistful, british
  ]
 }
 artists: {
  id: 35,
  name: "Seal",
  description: "wrote kiss from a rose"
  verified: true
 }
 playlists: {
  id: 234,
  ownerId: 31,
  name: "test playlist"
  playlistId: 12
  public: true
  }
 playlistJoins{
  songId:12
  playlistId:31
 }
 albums: {
 59: {
  id: 59,
  artistId: 35,
  featuredArtistIds: [
  345,234,11,65,61
  ],
  name: "Seal 2",
  releaseDate: 'March 10th, 1995',
  albumDescription: "im a seal album"
 }
 } 
 Likes: {
  1:{
   id: 1,
   userId: 3,
   likeTypes: [song, album, playlist],
   likedId: 34
  }
 }
 
 followTable: {
  id: 51,
  userId: 3,
  followType: [user, artist],
  followedId: 34
}
errors: {
 login: ["Incorrect username/password combination"],
 songForm: ["Song cannot be blank"],
 playlists: ["Playlists cannot be empty"],
  },
session: { currentUserId: 34 }
}
```
