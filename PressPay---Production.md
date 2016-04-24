### Before Pushing to Production


1. Update Stable Tag in readme.txt
2. Update Changelog in readme.txt
3. Update Version in press-pay.php

### Git Setup

First, make sure the "production" remote is setup correctly on your local machine:

    $git remote show production
    * remote production
      Fetch URL: atomicbr@kona.asmallorange.com:press-pay.production
      Push  URL: atomicbr@kona.asmallorange.com:press-pay.production
      HEAD branch: production
      Remote branches:
        master     tracked
        production tracked
      Local branch configured for 'git pull':
        production merges with remote production
      Local refs configured for 'git push':
        master     pushes to master     (fast-forwardable)
        production pushes to production (fast-forwardable)

### SVN Setup

The official svn repo is on kona.asmallorange.com.

    atomicbr@kona [~/press-pay.svn]# svn up
    At revision 810327.

### Remote Production Setup

When you push to production on kona, the source tree will be copied to the svn repo:

    atomicbr@kona [~/press-pay.production/hooks]# cat post-receive
    #!/bin/sh
    GIT_WORK_TREE=/home/atomicbr/www/leanpipeline.com/wp-content/plugins/press-pay git checkout -f production
    cp -r /home/atomicbr/www/leanpipeline.com/wp-content/plugins/press-pay/* /home/atomicbr/press-pay.svn/trunk/
    GIT_WORK_TREE=/home/atomicbr/www/leanpipeline.com/wp-content/plugins/press-pay git archive --prefix press-pay/ --output /home/atomicbr/www/press-pay.zip production

### SVN

**Test trunk/ as press-pay.zip**

    dixon~$ssh atomicbr@asmallorange
    X11 forwarding request failed on channel 0
    Last login: Sun Apr 24 17:32:19 2016 from 67.169.97.69
    atomicbr@atomicbroadcast.net [~]# cd press-pay.svn/
    atomicbr@atomicbroadcast.net [~/press-pay.svn]# ls
    ./  ../  .svn/  assets/  branches/  tags/  trunk/
    atomicbr@atomicbroadcast.net [~/press-pay.svn]# zip -r ~/press-pay.zip trunk/

Then, from your local machine, copy down the zipfile:

    dixon~$scp atomicbr@asmallorange:~/press-pay.zip .

**Copy trunk/ to a new tags directory**

    atomicbr@kona [~/press-pay.svn]# svn cp trunk tags/1.4
    A         tags/1.4

**Check in the changes**

    atomicbr@kona [~/press-pay.svn]# svn ci -m "tagging version 1.4"
    Authentication realm: <http://plugins.svn.wordpress.org:80> Use your WordPress.org login
    Password for 'presspay':
    Adding         tags/1.4
    Sending        tags/1.4/app/controller/controller.php
    Sending        tags/1.4/app/controller/presspay.controller.php
    Sending        tags/1.4/app/view/presspay.view.php
    Sending        tags/1.4/readme.txt
    Sending        trunk/app/controller/controller.php
    Sending        trunk/app/controller/presspay.controller.php
    Sending        trunk/app/view/presspay.view.php
    Sending        trunk/readme.txt
    Transmitting file data ........
    -----------------------------------------------------------------------
    ATTENTION!  Your password for authentication realm:

       <http://plugins.svn.wordpress.org:80> Use your WordPress.org login

    can only be stored to disk unencrypted!  You are advised to configure
    your system so that Subversion can store passwords encrypted, if
    possible.  See the documentation for details.

    You can avoid future appearances of this warning by setting the value
    of the 'store-plaintext-passwords' option to either 'yes' or 'no' in
    '/home/atomicbr/.subversion/servers'.
    -----------------------------------------------------------------------
    Store password unencrypted (yes/no)? no

    Committed revision 810342.