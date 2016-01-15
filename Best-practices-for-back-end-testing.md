## How to test a View

Django Views are really hard to unit test, because they rely on many variables. The Django guides recommend to test views by sending a request using the test client; it's a good approach but it's also slowing down tests.

Here'e a slightly alternative approach, which is quicker.

#### Test if URLs are linked to the correct views.

1. Test if the URL name space reverses to the correct URL.
2. Test if the URL is linked to the correct View. Simply compare the class names of the expected view and the one that was actually resolved.

```python
# test_urls.py

def test_password_reset(self):
    # test if the URL name space reverses to the correct URL
    actual = reverse('accounts:password_reset')
    expected = '/account/password/reset/'
    self.assertEqual(actual, expected)

    # test if the URL is linked to the correct view
    resolved = resolve('/account/password/reset/')
    actual = resolved.func.__name__
    expected = views.PasswordReset.__name__
    
    self.assertEqual(actual, expected)
```

#### Testing a view's response

1. Create a request using Django REST Frameworks [APIRequestFactory](http://www.django-rest-framework.org/api-guide/testing/#apirequestfactory)
2. Render the response using the View directly
3. Run assertions against the response

```python
def test_view(self)
    # create the request 
    request = APIRequestFactory().post('/account/activate/', {
        'uid': encode_uid(user.pk),
        'token': token
    })

    # Render the response using the view
    response = AccountVerify.as_view()(request).render()

    # Assert the response
    self.assertEqual(response.status_code, 200)
    self.assertIn('some content', response.content.decode("utf-8"))
```