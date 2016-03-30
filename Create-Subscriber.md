Every subscriber must import as so:

```
from pypubsub import pub
```


A subscriber must be a python file saved in the subscriber subdirectory of the application. 

The subscriber should take the following as input message type, search term and window as below.

Message type tells the subscriber what form of message it will receive. This is passed to it as standard.

The search term will normally be what is used to determine the topic name that the subscriber subscribes to.

window is in the standard default subscriber set to None. This is because the application should be able to be run without a gui. When passed a value this will be of the form of a fscTab class. Which the subscriber can alter as it sees fit.

In order for the system to be able to run it the subscriber must be named ``<some name>Subscriber.py`` with a class of the same name inside.

For example ``TwitterSubscriber.py``

```
class TwitterSubscriber:
	def __init__(self, msg_type, topic_name, window=None):
```

For a subscriber to receive messages from the publisher it must subscribe to the correct topic and pass a method that will take the data.

Example subscribing to the topic:

```
hard_bind = pub.subscribe(self.listener, topic_name)
```

self.listener is a method and topic_name is the search term passed to the subscriber. Be sure to check that the publisher is also sending messages to the search term. Do not add brackets "()" to the method when passing as this will cause the method to be run not an instance of the method to passed.

You must bind the result of the method pub.subscribe() to a variable so that it will not be garbage collected by the python garbage collector. Which would mean the subscription will not exist when the publisher publishes a message.

You do not need to do anything more with hard_bind but ensure that it is not a within a local method and cannot be dereferenced until the application closes or the subscriber is closed.


Below is a basic example of what the listener should look like anything in [] is not necessary unless specified in the sendMessage function run in the publisher.
 
Example 

```
def listener(self, arg1[, arg2, arg3, ...]):
```

Normally on one argument is sent so only arg1 is required.

NB: this is an example of kwargs which are prefered by python.
Further information can be found in the pypubsub wiki.