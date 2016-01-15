#### Testing request actions

To test actions that send asynchronous requests to the server, use [redux-mock-store](https://github.com/arnaudbenard/redux-mock-store) to mock a store and [nock](https://github.com/pgte/nock) to mock server responses.

Use it like:

```javascript
nock(SETTINGS.API_BASE)
  .post('/account/logout/', {})
  .reply(200)

const expectedActions = [
  { type: messageActions.REQUEST_START, keepMessages: true },
  { type: accountActions.LOGOUT_SUCCESS },
  { type: messageActions.REQUEST_DONE, keepMessages: true }
]

const store = mockStore({}, expectedActions, done);
store.dispatch(accountActions.accountLogout())
```