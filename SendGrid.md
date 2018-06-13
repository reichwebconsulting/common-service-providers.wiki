# SendGrid

[SendGrid](https://www.sendgrid.com/) is a transactional email service that provides an easy-to-use PHP client via composer. 

## Usage

    $container = new Pimple\Container();
    $container->register(new RWC\ServiceProviders\SendGrid());

    // Returns a \SendGrid
    $sendgrid = $container['sendgrid'];  

## Dependent Resources

* **config** - The SendGrid ServiceProvider is dependent on the existence of a `Configuration` service, registered at the `config` key in the container. The `Configuration` service should be an array or implement `ArrayAccess`.

## Registered Services

* **sendgrid** - Returns the same instance of SendGrid

## Configuration

The SendGrid ServiceProvider required a `Configuration` registered in the container which must provide the following settings:
    
    /*
     * Configuration array with SendGrid configured with API key only.
     */
    ['sendgrid' => 'apiKey' ]

    /*
     * Configuration array with SendGrid configuration specified as a
     * subarray with "apiKey" and optional "options"
     */
    [
        'sendgrid' => [
            'apiKey' => 'valid_sendgrid_api_key',
            'options' => [ /* Options array to pass directly to SendGrid constructor */ ]
        ]
    ]