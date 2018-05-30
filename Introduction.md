Kadopon is built using Phaser for the game client and a C++ WebSockets game
server.

## Getting Started

If you haven't already, check out the following resources for the game client:
 * [Jest](https://facebook.github.io/jest/)
 * [Mongoose](http://mongoosejs.com/docs/guide.html)
 * [MongoDB](https://docs.mongodb.com/)
 * [Phaser3](https://phaser.io/phaser3/gettingstarted)

Otherwise check out the following for C++ development in the backend:
 * [Catch CLI](https://github.com/catchorg/Catch2/blob/master/docs/command-line.md)
 * [Simple WebSocket Server](https://github.com/eidheim/Simple-WebSocket-Server)
 * [Genericized lambdas](https://solarianprogrammer.com/2014/08/28/cpp-14-lambda-tutorial/)
 * [Smart Pointers](https://www.meetingcpp.com/blog/items/an-overview-on-smart-pointers.html)

## Contributing

Anyone can contribute! Check out the issues we have, fork the repository, and close issues using [these](https://help.github.com/articles/closing-issues-using-keywords/) guidelines when submitting a pull request. For the collaborators - people with push access - please just close issues via commits in the MERGE request commit; make sure you're working on your own branch. The commit should look like this:

```
fixes #<issue number> | description
```

That way we can take advantage of the poverty automation GitHub generously provides us by default. There's nothing wrong with manually closing issues though, especially if you forgot to commit in that manner. Non-closing commits should still retain some semblance of organization, however:

```
#<issue number> | description
```

That way we can keep track of what's going on with collaborator commits. Don't feel restricted by this if you're creating a pull request to submit though - but it definitely would be appreciated.

For more information, check [this](Code%20Guidelines.md#contributing-for-collaborators).
