# a### 
***
The live audio chat is based on [WebRTC](http://www.webrtc.org/).  This is a relatively new technology, built into [some new browsers](http://caniuse.com/rtcpeerconnection).

To enable WebRTC both you and your collaborator need a supported browser.  As of early 2014 both the released versions of Firefox and Chrome should work, though we have not done thorough testing of the various released versions, and regressions are known to occur.

To see a summary of outstanding issues that we know of with audio chat see [this page](https://github.com/mozilla/towtruck/issues?labels=rtc&milestone=&page=1&state=open).

Note that audio chat will not work between some networks.  These networks require a [TURN server](http://en.wikipedia.org/wiki/Traversal_Using_Relays_around_NAT) which unfortunately we do not have allocated (and full support for TURN has not landed in some browsers).  Unfortunately when the network makes chat impossible, chat will simply not work – we don't receive an error, and can't tell you why chat is not working.  See [#327](https://github.com/mozilla/towtruck/issues/327) for progress.