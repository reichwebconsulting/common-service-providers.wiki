# PDO

`PDO` is PHP's built-in object-oriented database layer. Connections are built by passing a DSN string, username, and password to the `PDO` class' constructor.

## Usage

    $container = new Pimple\Container();
    $container->register(new RWC\ServiceProviders\Pdo());

    // Returns a \PDO
    $sendgrid = $container['pdo'];  

## Dependent Resources

* **config** - The PDO ServiceProvider is dependent on the existence of a `Configuration` service, registered at the `config` key in the container. The `Configuration` service should be an array or implement `ArrayAccess`.

## Registered Services

* **pdo** - Returns a factory function that creates a `PDO` instance from the configuration
* **database** - Returns a factory function that created a `PDO` instance from the configuration

## Configuration

The `PDO` ServiceProvider required a `Configuration` registered in the container which must provide the following settings:
    
    /*
     * A Single configuration
     */
    [
        'pdo' => [
            'dsn' => 'connection string',
            'username' => 'username',
            'password' => 'password',
            
            // Optional arguments
            'options' => [ /* list of PDO options */],
            'attibutes' => [ /* key/value pairs of PDO Attributes to set */
        ]
    ]

    /*
     * One or more named instances.
     */
    [
        'pdo' => [
            'shipping' => [
                'dsn' => 'connection string',
                'username' => 'username',
                'password' => 'password',
            
                // Optional arguments
                'options' => [ /* list of PDO options */],
                'attibutes' => [ /* key/value pairs of PDO Attributes to set */
            ],
            ...
        ]
    ]