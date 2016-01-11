### Configure web.xml to use jRules.

Add the context param and listener

```python
params = {'access_token' : meli.access_token}
response = meli.get(path="/users/me", params=params)
```