On The Server
=============

Create Bare Git Repository on the Server:
-----------------------------------------

    atomicbr@kona [~]# mkdir wordio.git
    atomicbr@kona [~]# cd wordio.git/
    atomicbr@kona [~/wordio.git]# git init --bare
    Initialized empty Git repository in /home/atomicbr/wordio.git/

Edit Post-Receive Hook:
-----------------------

    atomicbr@kona$cat press-pay.git/hooks/post-receive
    #!/bin/sh
    GIT_WORK_TREE=/home/atomicbr/www/leanpipeline.com/wp-content/plugins/press-pay git checkout -f test

Make Post-Receive Hook Executable:
----------------------------------

    atomicbr@kona$chmod ugo+x press-pay.git/hooks/post-receive

Create Directory for Git Work Tree:
-----------------------------------

    atomicbr@kona$mkdir /home/atomicbr/www/leanpipeline.com/wp-content/plugins/press-pay

Locally
=======

Make sure the remote "test" is pointing to kona.asmallorange.com:
-----------------------------------------------------------------

    $git remote show test
    * remote test
      Fetch URL: atomicbr@kona.asmallorange.com:press-pay.git
      Push  URL: atomicbr@kona.asmallorange.com:press-pay.git
      HEAD branch: test
      Remote branches:
        master tracked
        test   tracked
      Local refs configured for 'git push':
        master pushes to master (up to date)
        test   pushes to test   (up to date)

    

Then, you can test your changes on leanpipeline.com.