* Mock API:  After finishing the frontpage establishment, we can start coding on APIs and switch to the real web services when they are ready by using a mock API. I use a simple tool called MockAPI which provides the service of mocking up APIs. It can help developers to generate custom data and preform operations on it using RESTful interface. All you need to do is to agree on the real API’s proposed design and mock it accordingly. There are other platforms providing similar services such as Mocky, Mockable, Mockoon, WireMock and so on. 
* Useful links: 
1. MockAPI: https://www.mockapi.io/
2. MockAPI documentation: https://www.mockapi.io/docs

* For example, from endpoint https://5cdc6232069eb30014202d8e.mockapi.io/profile, you can get all the three profile data as a JSON array, while from https://5cdc6232069eb30014202d8e.mockapi.io/profile/1, you can get the JSON object of client 1's profile. 

![image1](https://user-images.githubusercontent.com/48326397/60552833-6c0e1800-9cfe-11e9-8b00-28087b19a9f0.png)

* Here is the function of **GET** profile data from this mock endpoint:
1. In _service.js_: 
```javascript
function getClient(client_id) {
  localStorage.removeItem("client");
  return (
    fetch(`https://5cdc6232069eb30014202d8e.mockapi.io/profile/${client_id}`)
      // We get the API response and receive data in JSON format...
      .then(response => response.json())
      // ...then we locally store data
      .then(client => {
        localStorage.setItem("client", JSON.stringify(client));
        //console.log("client is:" + localStorage.getItem("client"));
        const client = localStorage.getItem("client");

        return client;
      })
  );
}
```
2. In _profile.js_, set state in componentDidMount:
```javascript
class Profile extends React.Component {

...

  componentDidMount() {
    this.setState({
      client: JSON.parse(localStorage.getItem("client"))
    });
  }
...
  render(){
    return(
      <div>{client.firstname} {client.surname}</div>
      ...
    )
  }
}
```
* **UPDATE** profile data:
1. In _service.js_:
```javascript
function updateProfile(client_id, data) {
    return fetch('https://5cdc6232069eb30014202d8e.mockapi.io/profile' + client_id, {
        method: 'PUT',
        mode: 'CORS',
        body: JSON.stringify(data),
        headers: {
            'Content-Type': 'application/json'
        }
    }).then(res => {
        return res;
    }).catch(err => err);
}
```
2. Define and set state,  update an object with setstate:
```javascript
...
  constructor(props) {
    super(props);
    const clientToEdit = JSON.parse(localStorage.getItem("client"));
    this.state = {
      basic: {
        client_id: clientToEdit.client_id,
        firstname: clientToEdit.firstname,
        surname: clientToEdit.surname,
        dob: clientToEdit.dob,
        gender: clientToEdit.gender,
        last_access: clientToEdit.last_access,
        service_language: clientToEdit.service_language
      },
      isEditBasic: false, ///remove from state
    };
    this.handleChange = this.handleChange.bind(this);
    this.handleSubmit = this.handleSubmit.bind(this);
  }
  render() {
        return (
            <div>
                <strong>Service Language:</strong>{" "}
              <select
                value={this.state.basic.service_language}
                onChange={this.handleChange}
              >
                <option value="English">English</option>
                <option value="French">French</option>
              </select>
                      
            </div>
        );
    }
```
3. function _handleChange_ and _handleSubmit_: 
```javascript
handleChange(event) {
    this.setState({
      basic: {
        ...this.state.basic,
        service_language: event.target.value
      }
    });
  }
handleSubmit(event) {
    event.preventDefault();
    this.setState({
      isEditBasic: false
    });
    userService.updateLanguage(this.state.basic.client_id, this.state.basic);
}
```