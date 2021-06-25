Welcome to the simple_sip_server wiki!

# Introduction

## References

* [VoIP protocols](https://en.wikipedia.org/wiki/Category:VoIP_protocols)
* https://webrtcglossary.com/

* SIP
  * https://tools.ietf.org/html/rfc3261
  * SIP: https://tools.ietf.org/html/rfc3261
    * 9 canceling a request
  * https://www.ecg.co/blog/125-sip-and-fragments-together-forever
  * https://support.yeastar.com/hc/en-us/articles/360009806434-Brief-Introduction-of-SIP-and-SDP-Protocol-
  * sip-tester
* SDP - Session Description protocol:
  * Seems to be a sub message to SIP(TODO which request (as options to the invite?))
  * https://tools.ietf.org/html/rfc4566
  * https://andrewjprokop.wordpress.com/2013/09/30/understanding-session-description-protocol-sdp/
  * https://webrtchacks.com/anatomy-webrtc-sdp/
  * https://webrtcglossary.com/sdp/
* STUN - returns external IP address
  * https://www.3cx.com/blog/voip-howto/stun-details/
  * https://tools.ietf.org/html/rfc5389
  * http://www.stunprotocol.org/
  * https://github.com/balena/stun-msg
  * https://github.com/alhasanmridha/stun
  * https://github.com/jselbie/stunserver
* TURN - relays media
  * https://pkgs.alpinelinux.org/package/edge/community/x86/coturn
* https://webrtcglossary.com/ortc/
* https://bloggeek.me/webrtc-server/
* UDP fragmentation
  * https://wiki.4psa.com/display/KB/How+to+deal+with+fragmented+UDP+packets
* ICE
  * https://webrtcglossary.com/ice/
* WebRTC - Web Real-Time Communication
  * https://en.wikipedia.org/wiki/WebRTC
  * https://webrtc.org/
  * (setting up a session)[https://www.twilio.com/docs/stun-turn/faq]

Terms:
  * https://serverfault.com/questions/517769/voip-network-components-difference-between-signaling-gateway-media-gateway-so



Projects:

* https://github.com/onmyway133/awesome-voip

## Vocabulary

* VoIP -
* Voice chat - voice messages sent, like text messages.
* SIP - Session Initiation Protocol
  * Signal and control for communication
  * Establish and terminates communications
  * most commonly used for: Voice and video over IP network
  * does not carry voice
  * SIP Ports
    * Plain text uses TCP/UDP 5060
    * TLS uses TCP/UDP 5061
  * SIP Packet structure
    * Similat to HTTP
    * Marked with Uniform Resource Identifier
      * sip:username:password@host:port
  * End devices that use SIP are called user agents.
  * Proxy acts as both client and server
  * Proxy accepts requests and forwards to endpoint.
  * SIP between UA and proxy
  * SIP between gateways.
* UC - Unified Communications
* UA - User Agent. SIP End device.
* H.323 - Signal and control protocol
  * Usually uses TCP/UDP 1718 to 1720
  * frequently acts as a gateway for VoIP services
  * Media Gateway Control Protocol
    * Plain-texst signaling and control
    * Gateway to PSTN
    * Little intelligence to gateways
      * Acts more as a conduit for the phone system to control
   * port:
     * TCP 2428
     * UDPO: 2427
* WebRTC
* RTP -
  * Transfer voice
  * Error concealment algorithm, help sustain some packet loss.
  * RTP delivery
    * UDP ports 16384-32767
    * RTP stream ports are even numbered
    * RTCP ports are odd
    * Profile type specifies audio codec.
      * G.711, G.723, G.726, etc.
* RTCP - Real Time Control Protocol
  * Carries voice for many control protocols
  * Sends stats to call participants through control protocol
  * RFC3550
* SRTP
* ZRTP
* apps
  * VoIPi: https://help.ubuntu.com/community/SoftPhone
    * ekiga
    * jitsi
    * discord
    * twinkle (Qt)
  * chat
    * mumble (Qt)


Project ArcDoc [Architecture Documentation](arc_doc)

