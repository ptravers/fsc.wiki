Every publisher must import as so

```
from pypubsub import pub
```

A publisher must be stored in the publisher subdirectory of the application.

With the name ``<some name>Publisher.py``

The publisher should have a class of the same name as below which receives the search_term, the message type and the number of messages per run.

```
class TwitterPublisher:
	def __init__(self, message, term, count = 5):
```

In the above example ``message`` is message type. ``term`` is the search term being gathered. Both of these will be strings. ``count`` is the number of messages sent per publish.

The Publisher must send a message by way of the ``pub.sendMessage`` function see below.
```
    def puiblish(self):
		msg = self.get_data(self.count)
		pub.sendMessage(self.search_term, arg1=msg)
```

sendMessage must always be run with the following paramaters [] are to illustrate that multiple args can be passed and are only to demonstrate that these are not necessary:

```
   pub.sendMessage(topic_name, arg1=some_variable[, arg2=some_variable, ...])
```

In the above example self.get_data builds the message from the data obtained from twitter.

As you can see below the message is constructed by first sending a link that has been built and then removing required data from the resulting json object.

```
def get_data(self, count):
	search_link = self.search_link_base + self.search_term + "&count=" + str(count)
	output = self.client.request(search_link)
	msg_array = []
	msg_array.append(self.get_rate())
	for x in range(len(output.get('statuses'))):
		msg = StandardMessage()
		msg.mentions = output.get('statuses')[x]['entities']['user_mentions']
		msg.id = output.get('statuses')[x]['id_str']
		msg.shares = str(output.get('statuses')[x]['retweet_count'])
		msg.likes = str(output.get('statuses')[x]['favorite_count'])
		msg.hashtags = output.get('statuses')[x]['entities']['hashtags']
		msg.url = self.link_base + output.get('statuses')[x]['user']['screen_name'] + '/status/' + msg.id
		msg.comment = str(output.get('statuses')[x]['text'])
		msg.followers = str(output.get('statuses')[x]['user']['followers_count'])
		msg.following = str(output.get('statuses')[x]['user']['friends_count'])
		msg.shared = str(output.get('statuses')[x]['retweeted'])
		msg_array.append(msg)
	return msg_array
```