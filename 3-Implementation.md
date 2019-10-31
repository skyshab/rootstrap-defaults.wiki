The Rootstrap Defaults module provides a few action hooks that can be used in your theme/plugin code to manage defaults. 


## Add defaults to Collection

This action makes the CustomizeDefaults Collection available for adding defaults. 

**Hook:** "rootstrap/defaults" 

For example:

```
add_action("rootstrap/defaults", function($defaults){
    $defaults->add( 'my-customize-setting', '#ffffff' );
    $defaults->add( 'my-other-customize-setting', '#000000' );    
});
```
This will automatically register the defaults with Customize Register. 

## Function

To implement the default value when defining styles, a custom version of the "get_theme_mod" function is available. The function works in a similar manner to the original, but contains additional hooks for handling the default value, and an additional parameter for controlling whether the default value should be output or not. 

`get_theme_mod( $id, $fallback, $render ) {}`

$id - The setting id.

$fallback - If no value set, use this. This allows you to add in a fallback directly where using the function. 

$render - If there is a default value set, should it be rendered? 

To further clarify the purpose of the $render value: You may set a default to be used in the Customizer. The user sees the "reset" button in the control, and clicking it sets the customizer value to the defined default. Do we want to render this value in the inline styles or not? This depends on whether the default value is set within the stylesheet. 

As a child theme creator, this would allow you to sync the default values in the customizer with the child theme's stylesheet. No need to render the defaults inline if they are already in the stylesheet. 

Example usage:

```
 use function Rootstrap\Defaults\get_theme_mod as mod;

 $my_value = mod('my-customizer-setting', null, true);

```
The above will assign "$my_value" to the theme mod for 'my-customizer-setting', and if a default is defined, it will be output. 


Our theme_mod function contains three filters:

**Filter:** "rootstrap/mods/{$id}/value" - Override for the value to be output

**Filter:** "rootstrap/mods/{$id}/default" - The default value to be used if setting not defined.

**Filter:** "rootstrap/mods/{$id}/default/render" - Whether or not to render the value when it is the default. 
