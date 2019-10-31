The Rootstrap Defaults module allows you to define the default values used by the customizer controls. The values defined here can also be used when rendering styles/settings on the front end. 

Normally, when setting a customizer control default, you would need to make sure this same value is specified somewhere in the project CSS. Having these values defined in the config file allows you to handle both aspects at once. 

This works especially well when using child themes, which can provide an override for the defaults so that the customizer settings match the child theme. 

## Defining the defaults

The defaults can be registered in the following manner:

```
add_action( 'rootstrap/defaults', function($defaults) {

    $defaults->add( 'my-customizer-color-setting', "#eaeaea" );
    $defaults->add( 'my-customizer-font-size-setting', "18px" );
    
    // to remove later
    $defaults->remove( 'my-customizer-font-size-setting' );

});
```
The default values set here will be used for the initial value of the corresponding customizer controls. Any controls with a "reset" button would be reset to this value. 

## Using the defaults for styles

In addition to being used for the default customizer control values, the defaults can also be used when outputting styles. Rootstrap Defaults includes a custom implementation of the `get_theme_mod` function, which includes several additional filters that work with the defaults we've registered. 

Our custom version of get_theme_mod contains three filters. 

The first can be used to override the value, no matter what the stored value or fallback is.  

The filter for this, replacing {$id} with the customizer setting id:
 
`"rootstrap/mods/{$id}/value"`


The next filter can be used to override the fallback value for when there is not a value saved for the customizer setting. This filter is used to add our registered defaults as fallbacks for the settings when the values are being rendered. 

The filter for this, replacing {$id} with the customizer setting id:

`"rootstrap/mods/{$id}/default"`

The final filter is for a boolean that determines whether the value should be rendered if it matches the registered default. This is useful when your default styles are included in your main CSS file, and there's no need to render them since they are already defined. On the flip side, if you change the default from a child theme, you can opt to render the default styles anyway. This allows the child theme to redefine the defaults without having to add the modified default CSS in its stylesheet. By default, our function will not render the value if it is set as the default. 

The filter for this, replacing {$id} with the customizer setting id: 

`"rootstrap/mods/{$id}/render"`

## Using the function

To use the custom get_theme_mod function, you can either import it at the top of your file like so:

```
use function Rootstrap\Defaults\get_theme_mod;
```

Or just add the namespace when calling the function:

```
$value = \Rootstrap\Defaults\get_theme_mod('my-setting-id');
```

Our custom function is called much like the original, but with an additional parameter.  

The first parameter is the customizer setting id. 

The second parameter is the fallback to use if no value is saved for the setting. If a default is being set elsewhere using the available hook, you can pass in null for this parameter if necessary. 

The third and final parameter is the "render when default" flag. This is a boolean value that determines whether the value should be output if it matches the registered default for the setting. 

So, this example would render the value even when matching the registered default. 

```
$value = get_theme_mod( 'my-setting-id', null, true );
```

The "render when default" flag is false by default. However, if you pass in a fallback directly in the function, it will assume you want to render the value. The 'render' filter is applied after this, so this can still be altered before actually rendering. This makes the function behave more like the original, and not require an additional parameter in these cases. 

```
$value = get_theme_mod( 'my-setting-id', 'my fallback value' );
```

