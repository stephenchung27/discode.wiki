Discode's components are organized as follows:

**Logged out:**
* Root
  * App
    * NavBar
    * Main content
    * Footer

**Logged in:**
* Root
  * App
    * Servers
      * Server Bar
    * Channels/Friends
      * User Info/Menu
    * Messages
    * Server members

The following routes, defined in `App`, will render components.
* /
  * Splash
* /login
  * SessionForm
* /register
  * SessionForm
* /channels/@me
  * DirectMessagesIndex
* /channels/@me/:userId
  * DirectMessagesIndex
    * UserSearchForm
    * DirectMessage
      * Message
      * MessageForm
* /channels/:serverId/:channelId
  * ChannelIndex
    * Channel
      * Message
      * MessageForm

**Modals:**

* Create/Join Server
* User Search
