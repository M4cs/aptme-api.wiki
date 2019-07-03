# APTMe API Documentation

**Endpoint:** `https://aptme.io/api/top`

**Endpoint Description:** This endpoint will return the top viewed repositories on APTMe in realtime.

**Method:** `GET`

**Example:**

Curl:

`curl https://aptme.io/api/top`

Python:

```python
import requests
import json

res = requests.get('https://aptme.io/api/top').content
print(json.loads(res))
```

<hr>

**Endpoint:** `https://aptme.io/api/package2json`

**Endpoint Description:** Returns Packages file as JSON for specific repository.

**Method:** `GET`

**Parameters:**

`repo` = Repository you'd like to grab packages for.

**Example:**

Curl:

`curl https://aptme.io/api/package2json?repo=https://apt.securarepo.io`

Python:

```python
import requests
import json

res = requests.get('https://aptme.io/api/package2json?repo=https://apt.securarepo.io').content
print(json.loads(res))
```