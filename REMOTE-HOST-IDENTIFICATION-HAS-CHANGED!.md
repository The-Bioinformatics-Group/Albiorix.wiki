Sometimes when you try to access Albiorix you might see something like this:

    mats@Slartibartfasts:~$ ssh -X USER@albiorix.bioenv.gu.se
    @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
    @       WARNING: POSSIBLE DNS SPOOFING DETECTED!          @
    @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
    The RSA host key for albiorix.bioenv.gu.se has changed,
    and the key for the corresponding IP address 120.251.158.230
    is unchanged. This could either mean that
    DNS SPOOFING is happening or the IP address for the host
    and its host key have changed at the same time.
    Offending key for IP in /Users/mats/.ssh/known_hosts:3
    @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
    @    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
    @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
    IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
    Someone could be eavesdropping on you right now (man-in-the-middle attack)!
    It is also possible that the RSA host key has just been changed.
    The fingerprint for the RSA key sent by the remote host is
    4b:1e:98:2e:01:e7:3e:0c:69:95:77:23:1e:d2:91:15.
    Please contact your system administrator.
    Add correct host key in /Users/mats/.ssh/known_hosts to get rid of this message.
    Offending key in /Users/mats/.ssh/known_hosts:3
    RSA host key for albiorix.bioenv.gu.se has changed and you have requested strict checking.
    Host key verification failed.

    mats@Slartibartfasts:~$


This usually means that there is some maintenance work going on on Albiorix at the moment. For example, when a new login node is being installed, then this message usually occurs. However, it is also possible that the someone is doing something nasty, as the error message says, and that you are should contact the system administrator.  