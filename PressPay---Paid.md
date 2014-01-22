Upgrade through the endpoint:
-----------------------------

    curl --data "action=upgrade" http://leanpipeline.com/upgrade

Downgrade through the endpoint:
-------------------------------

    curl --data "action=downgrade" http://leanpipeline.com/upgrade


Depricated:
-----------
Add this to press-pay.php:

    $stripe_settings = get_option( 'stripe_settings' );
    $stripe_settings['payment'] = 'paid';
    update_option( 'stripe_settings', $stripe_settings );