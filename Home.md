The following is an outline for an abstract to be submitted for a talk at LAC 2015

NixOS for Musicians
Computer audio users and developers  need a reliable system, yet they also need to be able to try out new tools without compromising stability.
NixOS provides exactly that through the following mechanisms:

    Package isolation:

    you don't endanger your system by installing any crazy libraries that you need for some program or mixing multiple versions of them

    Rollbacks:

          Don't worry about upgrading, if anything goes wrong you can boot into an older system and figure out the issue when you have more time

    Snapshots:

    you can easily archive (part of) the system

     e.g. say you create an important piece today, but you want to work on it again in two years

    With NixOS you can archive a closure of the system (ie a set of binaries plus their configuration), and jump back to it later

Other benefits include:

    Collaboration:

    Musical:

    Share exactly the same tools so that you can collaborate without risk of corrupting files, or running into incompatibilities

    Development:

    you define your entire system in a single text file. 

    This is not only very handy for when you've got a worthwhile config that you want to backup or share, but also for fault finding, for example on IRC.

    Development:

    A developer can easily build and test multiple variants, e.g. using different versions of libraries

    as opposed to developing on Distro X, and hoping it also works on other distros ... or doing loads of work to test on every distro .. or asking others to test on their distros

    A user can share the exact build log, and the exact inputs of everything relevant to a package. This makes debugging significantly easier.