* Get a clientID for your website: https://developers.google.com/identity/sign-in/web/sign-in#before_you_begin
* npm install react-google-login
* Instruction: https://www.npmjs.com/package/react-google-login
```javascript
const responseGoogle = response => {
  console.log(response);
};
```
* In render: 
```javascript
<GoogleLogin
            clientId="92030295018-lak1o3rjblql7mb6cj2ofl21ruf8po58.apps.googleusercontent.com"
            render={renderProps => (
              <button
                onClick={renderProps.onClick}
                disabled={renderProps.disabled}
              >
                Use Google Account to Login
              </button>
            )}
            buttonText="Login"
            onSuccess={responseGoogle}
            onFailure={responseGoogle}
            cookiePolicy={"single_host_origin"}
          />
```