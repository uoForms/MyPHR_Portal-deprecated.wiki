* Mock API:  After finishing the frontpage establishment, we can start coding on APIs and switch to the real web services when they are ready by using a mock API. I use a simple tool called MockAPI which provides the service of mocking up APIs. It can help developers to generate custom data and preform operations on it using RESTful interface. All you need to do is to agree on the real API’s proposed design and mock it accordingly. There are other platforms providing similar services such as Mocky, Mockable, Mockoon, WireMock and so on. 
* Useful links: 
1. MockAPI: https://www.mockapi.io/
2. MockAPI documentation: https://www.mockapi.io/docs

* For example, from endpoint https://5cdc6232069eb30014202d8e.mockapi.io/profile, you can get all the three profile data as a JSON array, while from https://5cdc6232069eb30014202d8e.mockapi.io/profile/1, you can get the JSON object of client 1's profile. 

![image1](https://user-images.githubusercontent.com/48326397/60552833-6c0e1800-9cfe-11e9-8b00-28087b19a9f0.png)

* Here is the function of fetching profile data from this mock endpoint:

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
        const cli = localStorage.getItem("client");

        return cli;
      })
  );
}
```