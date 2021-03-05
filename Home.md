# sito-io: standard interfaces for transforming objects: I/O module

```shell script
pip install sito-io
```

## Casting a remote file seamlessly to a local file 

```python
import json
from sito_io.dctypes.resource import Resource

reso = Resource(uri='https://jsonplaceholder.typicode.com/posts') 
repr(reso) 
# Resource(uri='https://jsonplaceholder.typicode.com/posts', id='', type='', attrs={}, meta='', kind=<ResourceKind.FullyQualified: 3>, location_kind=<LocationKind.Network: 3>)
# at this point, Resource is an abstraction of a remote file. It just "points" to the endpoint. Let's make it a bit more tangible 

local_reso = reso.retrieve() # download the http file and store it locally. Optionally, we can pass filename=foo to send it to a specific location
repr(local_reso) 
# LocalResource(uri='file:///var/folders/wp/kcxqg3tx3sg5cyl2sq9hw6qh0000gn/T/tmpn3fbcw9h', id='', type='application/json', attrs={'user.origin.uri': 'https://jsonplaceholder.typicode.com/posts', 'user.charsets': '["utf-8"]'}, meta='', kind=<ResourceKind.FullyQualified: 3>, location_kind=<LocationKind.Local: 1>)
# this now acts like a path, we can open it directly!

with open(local_reso) as fp:
    data = json.load(fp)
print(data[:2]) 

"""
[{'userId': 1,
  'id': 1,
  'title': 'sunt aut facere repellat provident occaecati excepturi optio reprehenderit',
  'body': 'quia et suscipit\nsuscipit recusandae consequuntur expedita et cum\nreprehenderit molestiae ut ut quas totam\nnostrum rerum est autem sunt rem eveniet architecto'},
 {'userId': 1,
  'id': 2,
  'title': 'qui est esse',
  'body': 'est rerum tempore vitae\nsequi sint nihil reprehenderit dolor beatae ea dolores neque\nfugiat blanditiis voluptate porro vel nihil molestiae ut reiciendis\nqui aperiam non debitis possimus qui neque nisi nulla'}]
"""

# This LocalResource has a file:// scheme URI and a local path
local_reso.uri
'file:///var/folders/wp/kcxqg3tx3sg5cyl2sq9hw6qh0000gn/T/tmpn3fbcw9h'

local_reso.path()
# PosixPath('/var/folders/wp/kcxqg3tx3sg5cyl2sq9hw6qh0000gn/T/tmpn3fbcw9h')
```