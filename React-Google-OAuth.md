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
            clientId=YOUR_CLIENT_ID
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
* https://medium.com/@alexanderleon/implement-social-authentication-with-react-restful-api-9b44f4714fa