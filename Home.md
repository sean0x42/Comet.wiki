# Chat Wiki
Welcome to the chat project wiki. The plan is to host all site documentation alongside the website, but until then this wiki will server as an about section. 


# Python 3.X patch for gevent-socketio

In order to use gevent-socketio with Python 3 you must fix some source code in the socketio python package. Below are the changes I made to add Python 3 support, but your solution may vary depending on your case. The community has been attempting to add support for Python 3 for some time, but many of their pull requests are being ignored. The below list is not very practical, so maybe someday I will fork the repository and make the changes for myself.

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
