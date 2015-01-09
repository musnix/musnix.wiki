# NixOS for Musicians
Computer audio users and developers  need a reliable system, yet they also need to be able to try out new tools without compromising stability.
NixOS provides exactly that.

* NixOS is a declarative system. This means you define your entire system in a single text file. When you deploy such a configuration, it doesn't matter what the previous state of the system was; you get just what you defined. 
  So no more reinstalls, no matter how wild you hack!!

 * This is not only very handy for when you've got a worthwhile config that you want to backup, put under version control or share, but also for fault finding, for example on IRC.

 * It can also be used for musical collaboration: Share exactly the same tools so that you can work without risk of running into incompatibilities or corrupting files.

* Rollbacks:
  Don't worry about upgrading, if anything goes wrong you can boot into an older system and figure out the issue later, when it's convenient

* Snapshots:
  you can easily archive (part of) the system
  e.g. say you create an important piece that you want to work on again (possibly much) later
  With NixOS you can archive a closure of the system (ie a set of binaries plus their configuration), and jump back to it later

* Package isolation:
  you don't endanger your system by installing any crazy libraries that you need for some program or mixing multiple versions of them

TODO: check if devs really find this interesting/plausible:
* Testing:
  A developer can easily build and test multiple variants, e.g. using different versions of libraries
