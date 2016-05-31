**index.ejs**

Just a simple Input Form

```html
...
<!-- ################################################ Login ######################################################### -->

<div class="col-xs-4 col-xs-offset-1" style="margin-top: 30px;">
    <div class="container">
        <div class="row">
            <div class="col-sm-offset-1 col-sm-2 col-xs-12 text-center">
                <form name="signUpForm" action="/auth/signUp" method="post"> <!-- Creating a form to post SignUp to /auth/signUp -->
                    User Name:
                    <input name="userName" id="userName"> <!-- Input userName for post -->
                    <br/>
                    <br/>
                    Password:
                    <input name="password" id="password"> <!-- Input password for post -->
                    <br/>
                    <br/>
                    <input type="submit" value="Sign Up"> <!-- Submit post -->
                </form>
            </div>
        </div> <!-- /row -->
    </div> <!-- /container -->
</div> <!-- /v-center -->

<!-- ################################################ /Login ######################################################### -->
...
```