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
    * Channel/Direct Messages Bar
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
  * ServerIndex
    * ServerItem
  * DirectMessagesIndex
    * UserSearchForm
    * DirectMessageIndex
      * MessageItem
      * MessageForm
* /channels/:serverId/:channelId
  * ServerIndex
    * ServerItem
  * ChannelIndex
    * ChannelItem
    * ChannelMessageIndex
      * MessageItem
      * MessageForm

**Modals:**

* Create/Join Server
* User Search
