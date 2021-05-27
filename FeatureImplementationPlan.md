# Feature Implementation Plan


# Features


* Get two entities to "talk" u2u
  * Receive and reply to registration command
  * Implement DB(mnesia?)
  * Register entity
  * Register second entity
  * Handle Call command
    * Implement call in client
    * Implement call in server
  * Finish call set-up
  * Implement call clear-down
  * Audio
    * implement TURN? server
    * TURN client
    * send audio from one client to the other
* Get multiple entities to "talk" in group call
* Andoid client GUI
  * Simple GUI
  * transmit audio
  * receive audio
  * detect own IP address change(switch wifi net or wifi<->broadband)
  * addressbook?(be able to enter/select address)