```
entities: {
 users: {
  3: {
   userId: 3,
   Username: 'familyUsername',
   password-digest: example-text,
   session-token: example-text,
   region: USA,
    profile: {
     profileId: A, //userId + a char
     name: 'Jared',
     listenedSongId: [
      2345,234,12,65,236,23,23,23,23,23,56,234,234
     ],
     profile-img: 'link-goes-here',
     description: 'hi, im jared'
    }
  }
 }
 songs: {
  id: 34,
  name: 'Kiss From a Rose',
  authorId: 35,
  featuredArtistIds: [
   23,45
  ],
  songFile: 'url-goes-here',
  albumId: 59,
  release-date: 'July 15th, 1994',
  tags: [
   soul, 1990s, pop, wistful, british
  ]
 }
 artists: {
  id: 35,
  name: "Seal",
  description: "wrote kiss from a rose"
  birthday: 'January 43, 1969',
  background-url: 'picture-of-seal',
  verified: true
 }
 playlists: {
  id: 234,
  ownerId: 3A,
  name: "test playlist"
  songIds : [
   54, 234,12,1
  ],
  public: true
  }
 albums: {
 59: {
  id: 59,
  artistId: 35,
  featuredArtistIds: [
  345,234,11,65,61
  ],
  name: "Seal 2",
  release-date: 'March 10th, 1995',
  album-cover: 'album-cover-url'
  album-description: "im a seal album"
 }
 } 
 Likes: {
  1:{
   id: 1,
   userId: 3A,
   likeTypes: [song, album, playlist],
   likedId: 34
  }
 }
 
 followTable: {
  Id: 51,
  userId: 3A,
  followType: [user, artist],
  followedId: 34
}
```
