Test PressPay:

Make sure the remote "test" is pointing to kona.asmallorange.com:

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

    atomicbr@kona$cat press-pay.git/hooks/post-receive
    #!/bin/sh
    GIT_WORK_TREE=/home/atomicbr/www/leanpipeline.com/wp-content/plugins/press-pay git checkout -f test

Then, you can test your changes on leanpipeline.com.