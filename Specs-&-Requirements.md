# Specifications

## 1. Easy

## 2. Share cursor?
* Not accurate anyway.
* Too many cursors on the screen.
* Looks like cartons
* Purpose is only to show a region in a 2D/3Drenderer, so the visualization library should handle it.
* Use our custome togetherJS to get rid of it.

## 3. Voice, videos?

Just audio, video takes room and we do not want to re-do skype.

Need our TURN server to bypass firewalls/nats

http://www.html5rocks.com/en/tutorials/webrtc/basics/

test:
https://my.xirsys.com/dashboard

## 4. Style

Something as togetherJS or as Google Hangout??

## 5. Push all data at beginning?

Or Somebody can drag and drop data and others can see it?

Trying to figure out if we have all what we need in the functions defined in "Getting Started".

new viewer, create viewer, push data and then send message "new viewer... data..." and call back should be able to: create viewer, get data, connect event/handlers
also remove viewer event.

## 6. Auto join room?
Messes up things, use our custom togetherJS to handle that