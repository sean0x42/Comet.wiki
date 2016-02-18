# Chat Wiki
Welcome to the chat project wiki. The plan is to host all site documentation alongside the website, but until then this wiki will serve as an about section. 


# Technologies Used
__Frontend (Client-side Technologies):__
* [Mo.js](http://mojs.io/) - Javascript Motion Library
* [JQuery](https://jquery.com/) - Javascript Framework
* [Asual JQuery Address](http://www.asual.com/jquery/address/) - Deep Linking for JQuery
* [Socket.io](http://socket.io/) - Sockets

__Backend (Server-side Technologies):__
* [Django](https://www.djangoproject.com/) - Python Web Framework
* [gevent](http://www.gevent.org/) - Python Networking Library
* [greenlet](https://pypi.python.org/pypi/greenlet) - Concurrency, and a dependency of gevent.
* [gevent-websocket](https://pypi.python.org/pypi/gevent-websocket/) - Websockets for gevent
* [gevent-socketio](https://github.com/abourget/gevent-socketio) - Socket.io Implementation for gevent. [Python 3 patching details.](https://github.com/LuckehPickle/chat/wiki#python-3x-patch-for-gevent-socketio)


# Python 3.X patch for gevent-socketio

The [gevent-socketio GitHub repository](https://github.com/abourget/gevent-socketio) hasn't seen much love lately, as the main developer has moved on to work on bigger and better things. As such, it hasn't received an update in quite some time. If you plan on using gevent-socketio with Python 3, you must fix some source code in the socketio package. Below is a list of the changes I made to add support for Python 3, but your solution may vary depending on your case. This isn't ground breaking by any means, since the community has been attempting to add Python 3 support for quite some time, but many of their pull requests are going on unnoticed. Maybe some day I will fork the repository and make a django-socketio which fixes these problems.

* __socketio.server__ 
  * line 108 "except error, ex:" ==> "except error as ex:"
* __socketio.handler__ 
  * line 4 "import urlparse" ==> "from urllib import parse"
* __socketio.transports__ 
  * line 3 "import urlparse" ==> "from urllib import parse"
* __socketio.virtsocket__ 
  * line 365 "except (ValueError, KeyError, Exception), e:" ==> "except (ValueError, KeyError, Exception) as e:"
* __socketio.packet__ 
  * line 156 "except ValueError, e:" ==> "except ValueError as e:"
  * line 15, 23 & 29 "x.iteritems()" ==> "x.items()"
* __socketio.sdjango__
  * line 6 "from django.utils.importlib import import_module" ==> "from importlib import import_module" 
* __socketio.namespace__
  * line 170 "print "ERROR: ... ackId %s" % packet['ackId']" ==> "print("ERROR: ... ackId %s" % packet['ackId'])"
  * line 177 "print "Unprocessed packet", packet" ==> "print("Unprocessed packet", packet)"