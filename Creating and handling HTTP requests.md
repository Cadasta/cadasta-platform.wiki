The client implementation provides a wrapper around `XMLHttpRequest` to simplify making HTTP requests and to reduce boilerplate code. It returns a [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) that is resolved upon successful requests and rejected when a network error occurs or the server responded with an error status.

**Methods:**

```
Request.get(url, authenticate)
Request.post(url, data, authenticate)
Request.put(url, data, authenticate)
Request.patch(url, data, authenticate)
Request.delete(url, authenticate)
```

**Parameters:**

- `url` {String}. The request URL.
- `data` {object} Only required for `POST`, `PUT` and `PATCH` requests). JSON repesentation of data you want send with `POST`, `PUT` and `PATCH` requests.
- `authenticate` {Boolean}. Optional, defaults to `true`. Set to `true` if you want to sign the request with and `Authorization` header. The token is automatically added. 

**Example use:**

```javascript
import Request from '/src/request';

function handleSuccess(response) {
  // handle the response
}

function handleError(response) {
  // handle the response
}

Request.post('/some/url/', {some: "data"})****
  .then(handleSuccess, handleError)

```

To create and handle asynchronous HTTP requests actions need to be dispatched asynchronously. [Redux-thunk](https://github.com/gaearon/redux-thunk) is an action middleware to dispatch actions asynchronously.

Example use:

```javascript
export function accountLogin(userCredentials) {
  return dispatch => {
    dispatch(requestStart());

    return Request.post('/account/login/', userCredentials, false)
      .then(
        (success => {
          dispatch(postLoginSuccess(success, userCredentials.rememberMe));
          dispatch(requestDone());
        }),
        (error => {
          dispatch(postLoginError(error));
          dispatch(requestDone());
        })
      );
  }
}
```
