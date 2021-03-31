# Constructor
## `__construct( [array $options = []] )`
Class constructor.

- array `$options` Encode/decode options. @see [Options](https://github.com/php-enspired/simple-json/wiki/Options)

# Factory Methods
For convenience, each of the provided sets of encode/decode options has a corresponding factory method. See the [Options page](https://github.com/php-enspired/simple-json/wiki/Options) page for more details about each configuration.

## `default( void ) : Json`
Creates a new Json instance with default encode/decode options.

## `ascii( void ) : Json`
Creates a new Json instance with ascii encode/decode options.

## `hex( void ) : Json`
Creates a new Json instance with hex encode/decode options.

## `html( void ) : Json`
Creates a new Json instance with html encode/decode options.

## `pretty( void ) : Json`
Creates a new Json instance with pretty encode/decode options.