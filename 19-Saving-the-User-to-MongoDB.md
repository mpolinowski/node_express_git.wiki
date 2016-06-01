**authRoute.js**

SignUp save User to MongoDB

```javascript
var express = require('express');
var authRouter = express.Router();
var mongodb = require('mongodb').MongoClient;

var router = function () {
    authRouter.route('/signUp')
        .post(function (req, res) {
            console.log(req.body);
            var url =
                'mongodb://localhost:27017/libraryApp';
            mongodb.connect(url, function (err, db) { /* connect to local install of mongoDB */
                var collection = db.collection('users'); /* open users collection that is created on first signUp */
                var user = { /* Creation of a user object from req.body */
                    username: req.body.userName,
                    password: req.body.password
                };

                collection.insert(user, /* the user is automatically inserted into the users collection (collection is automatically created) */
                    function (err, results) {
                        req.login(results.ops[0], function () { /* user is no longer taken from req.body but from the results ops[0] limits the result to the {username, password, _id} JSON object */
                            res.redirect('/auth/profile');
                        });
                    });
            });

        });
    authRouter.route('/profile')
      .get(function(req, res) {
        res.json(req.user);
      });
    return authRouter;
};

module.exports = router;
```