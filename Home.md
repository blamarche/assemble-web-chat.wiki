Assemble Wiki. More content to come.

# assemble-chat-server
Assemble is a GPLv3, in-memory, full featured html chat system meant to be quick to set up and easy to host. It supports auto-expiration of messages, autoparses code, links, images, videos and more. No persistent storage is used to hold messages or user info.

## Features Implemented
* Golang based Https and Socket server
* User token generation/signup (pub/priv segments) and sign-in.
* New user invite process
* Ban/unban system
* In-memory only storage system for chat rooms, history, etc
* Manual message deletion
* Client-side addition of custom "emoticons/stickers"
* User-configurable per-message expiration time
* Create/Join Chat Rooms
* Phone friendly, Tablet friendly UI
* Auto-process message content for links, image embeds, etc
* User avatars
* Image uploads in messages
* Desktop notifications API
* List of users & online status
* Invite to chat rooms
* Private chat rooms with invite
* Direct Messaging
* Text message / email notifications
* Smilies
* Auto-embed video links
* Avatar generator
* Update page title when new messages and not focused. When focused, reset back
* Confirm leave room dialog / hide room
* Thumbs up / down smiley
* Per-image expand/collapse buttons
* Option to hide images by default.

## Yet To Be Implemented
* Use Gorilla sockets instead of socketio
* Direct messages to offline users
* Validation / error proofing
* Moderation process (ie /kick for the creator)
* "@user" highlights in messages

## Other Features to Consider
* Change UI to Reactjs + OnsenUI
* Optional token pass-phrase set on sign-up
* VOIP
* In-memory encryption of messages
* Inter-server communication system
