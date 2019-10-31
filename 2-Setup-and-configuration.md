Bind the Rootstrap Defaults Manager within a Hybrid\Tools\ServiceProvider class. 

Example Provider:

```
<?php
use Hybrid\Tools\ServiceProvider;
use Rootstrap\Rootstrap;
use Rootstrap\Defaults\Manager as RootstrapDefaults;

/**
 * Rootstrap service provider.
 *
 * @since  1.0.0
 * @access public
 */
class RootstrapProvider extends ServiceProvider {

    /**
     * Register classes and bind to the container
     *
     * @since  1.0.0
     * @access public
     * @return void
     */
    public function register() {

        /**
         * Rootstrap Core
         */
        $this->app->singleton( 'rootstrap', 
            new Rootstrap()
        );

        /**
         * Rootstrap Defaults
         */
        $this->app->singleton( 'rootstrap/defaults',
            new RootstrapDefaults()
        );        
    }

    /**
     * Boot Modules
     *
     * @since  1.0.0
     * @access public
     * @return void
     */
    public function boot() {
        $this->app->resolve('rootstrap')->boot();
        $this->app->resolve('rootstrap/defaults')->boot();
    }
}

```
