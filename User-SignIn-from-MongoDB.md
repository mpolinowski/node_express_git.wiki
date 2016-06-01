**index.ejs**

Creating the SignIn Form

```html
<!-- ################################################ Login ######################################################### -->

<div class="col-xs-4 col-xs-offset-1" style="margin-top: 30px;">
    <div class="container">
        <div class="row">
            <div class="col-sm-offset-3 col-sm-2 col-xs-12 text-center">
                <form name="signInForm" action="/auth/signIn" method="post"> <!-- SignIN -->
                    User Name:
                    <input name="userName" id="userName">
                    <br/>
                    <br/>
                    Password:
                    <input name="password" id="password">
                    <br/>
                    <br/>
                    <input type="submit" value="Sign In">
                </form>
            </div>

            <div class="clearfix visible-xs" style="margin-bottom: 20px;"></div>

            <div class="col-sm-offset-1 col-sm-2 col-xs-12 text-center">
                <form name="signUpForm" action="/auth/signUp" method="post"> <!-- SignUp -->
                    User Name:
                    <input name="userName" id="userName">
                    <br/>
                    <br/>
                    Password:
                    <input name="password" id="password">
                    <br/>
                    <br/>
                    <input type="submit" value="Sign Up">
                </form>
            </div>
        </div> <!-- /row -->
    </div> <!-- /container -->
</div> <!-- /v-center -->
<!-- ################################################ /Login ######################################################### -->

```

**authRoute.js**

SignIn save User to MongoDB

```javascript
var express = require('express');
var authRouter = express.Router();
var mongodb = require('mongodb').MongoClient;
var passport = require('passport'); /* Pull in passport for signIn */

var router = function () {
    authRouter.route('/signUp')
        .post(function (req, res) {
            console.log(req.body);
            var url =
                'mongodb://localhost:27017/libraryApp';
            mongodb.connect(url, function (err, db) {
                var collection = db.collection('users');
                var user = {
                    username: req.body.userName,
                    password: req.body.password
                };

                collection.insert(user,
                    function (err, results) {
                        req.login(results.ops[0], function () {
                            res.redirect('/auth/profile');
                        });
                    });
            });

        });
    authRouter.route('/signIn')
        .post(passport.authenticate('local', { /* user post is authenticated with passport local strategy */
            failureRedirect: '/' /* If user did not sign up first - redirect back to home */
        }), function (req, res) {
            res.redirect('/auth/profile'); /* If successfully authenticated go to profile page */
        });
    authRouter.route('/profile')
        .all(function (req, res, next) {
            if (!req.user) {
                res.redirect('/');
            }
            next();
        })
        .get(function (req, res) {
            res.json(req.user);
        });
    return authRouter;
};

module.exports = router;
```