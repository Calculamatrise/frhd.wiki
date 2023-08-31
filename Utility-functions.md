### getAuthorLeaderboard([page], [callback])
Fetch a page from the lifetime author leaderboard.

**Returns: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>**

### getCategory([category], [callback])
Serves as a "raw" utility function to fetch any category with no restrictions.

**Returns: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>**

### getComment(trackId, commentId, [callback])
Serves as a "raw" utility function to fetch any category with no restrictions.

**Returns: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Comment](https://github.com/Calculamatrise/frhd/wiki/Comment)>**

### getFeaturedGhosts([callback])
Serves as a "raw" utility function to fetch any category with no restrictions.

**Returns: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>**

### getPlayerLeaderboard([page], [callback])
Fetch a page from the liftime player leaderboard.

**Returns: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>**

### getRace(trackId, username, [callback])
Fetch race data from a track leaderboard.

**Returns: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Race](https://github.com/Calculamatrise/frhd/wiki/Race)>**

### getRandom(id, [callback])
Fetch a random track.

**Returns: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Track](https://github.com/Calculamatrise/frhd/wiki/Track)>**

### getTrack(id, [fields], [callback])
Fetch a track, or specific fields from the track's data.

**Returns: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Track](https://github.com/Calculamatrise/frhd/wiki/Track)>**

### getTrackLeaderboard(id, [callback])
Fetch a track's leaderboard.

**Returns: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>**

### getUser(id, [callback])
Fetch user data.

**Returns: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[User](https://github.com/Calculamatrise/frhd/wiki/User)>**