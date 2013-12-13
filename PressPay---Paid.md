Add this to press-pay.php:

    $stripe_settings = get_option( 'stripe_settings' );
    $stripe_settings['payment'] = 'paid';
    update_option( 'stripe_settings', $stripe_settings );