#### Testing component rendering

[Enzyme](http://airbnb.io/enzyme/) provides testing utilities for React components. Use it as much as possible as it keeps the test code short and readable.

Usage example:

```javascript
import React from 'react/addons';
import { fromJS } from 'immutable';

import { expect } from 'chai';
import { shallow } from 'enzyme';

const user = fromJS({ auth_token: '89usadih8sdhf' });

const wrapper = shallow(<Header user={user} />);
expect(wrapper.contains("Logout")).to.be.true;
expect(wrapper.contains("Profile")).to.be.true;
```

#### Testing form submission

Form submission usually invokes an action with a set of parameters. [React Test Utilities](https://facebook.github.io/react/docs/test-utils.html) provides functionality to programmatically fill form fields and simulate form submission.

Example use:

```javascript
const accountLogin = (credentials) => {
  expect(credentials).to.deep.equal({
    "username": "John",
    "password": "123456",
    "rememberMe": false
  })
};

const component = TestUtils.renderIntoDocument(<Login accountLogin={accountLogin} />);

var username = component.refs.username;
username.value = "John";
TestUtils.Simulate.change(username);

var password = component.refs.password;
password.value = "123456";
TestUtils.Simulate.change(password);

const forms = TestUtils.scryRenderedDOMComponentsWithTag(component, 'form');
TestUtils.Simulate.submit(forms[0]);
```

#### Testing actions that send HTTP requests

To test actions that send asynchronous requests to the server, use [redux-mock-store](https://github.com/arnaudbenard/redux-mock-store) to mock a store and [sinon.fakeServer](http://sinonjs.org/docs/#server) (scroll down a bit) to mock server responses.

Use it like:

```javascript


const server = sinon.fakeServer.create(); // overwrite XHR
server.autoRespond = true; // automatically respond to all requests

server.respondWith('POST', SETTINGS.API_BASE + '/account/logout/', JSON.stringify(response));

const expectedActions = [
  { type: messageActions.REQUEST_START, keepMessages: true },
  { type: accountActions.LOGOUT_SUCCESS },
  { type: messageActions.REQUEST_DONE, keepMessages: true }
]

const store = mockStore({}, expectedActions, done);
store.dispatch(accountActions.accountLogout())

server.restore(); // restore original XHR
```

If you need `fakeServer` in many tests throughout a test suite, you can create and restore `fakeServer` in [Mocha's `beforeEach` and `afterEach` hooks](https://mochajs.org/#hooks), respectively.
