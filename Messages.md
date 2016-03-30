Messages are just classes that contain variables that can be populated with the necessary information.

A message class should be stored in the messages subdirectory and named ``<some name>Message.py`` with a class of the same name ``<some name>Message``

eg

``StandardMessage.py``

```
class StandardMessage():
	def __init__(self):
		self.shares = "null"
		self.likes = "null"
		self.node = "null"
		self.comment = "null"
		self.url = "null"
		self.hashtags = "null"
		self.mentions = "null"
		self.shared = "null"
		self.id = "null"
		self.followers = "null"
		self.following = "null"
```
The message is converted into a dictionary or hashmap as it is called in other languages so that it can be converted in to json. This can be done with an inbuilt method like the one that follows:

```
def get_dict(self):
		return self.__dict__
```

It is also possible to convert directly in to json:

```
def get_message(self):
		return js.dumps(self.__dict__, sort_keys=True, indent=4, separators=(',', ':'))
```