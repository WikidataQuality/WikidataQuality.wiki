From https://www.jetbrains.com/phpstorm/help/configuring-xdebug.html

* Download the [XDebug extension](http://www.xdebug.org/download.php)  
  _(If you have XAMPP installed, you might already have XDebug; search for it in the XAMPP/php-directory)_

* Search for your php.ini
  * Disable Zend by marking the following lines as a comment:  
  _(I didn't have this lines in my php.ini with XAMPP ...)_
    ```ini 
    [Zend]  
    zend_extension_ts = "<path to ZendExtensionManager.dll>"  
    zend_extension_manager.optimizer_ts = "<path to Zend Optimizer>"  
    zend_optimizer.enable_loader = 0  
    zend_optimizer.optimization_level=15  
    zend_optimizer.license_path =  
    Local Variables:  
    tab-width: 4  
    End:  
    ``` 

  * Enable XDebug  
  _(If you already had XDebug, you can just un-comment the concerning lines)_
    ```ini
    [XDebug]
    zend_extension="<path to php_xdebug.dll>"
    xdebug.remote_enable=1
    xdebug.remote_port="<the port for XDebug to listen to>" (the default port is 9000)
    xdebug.profiler_enable=1
    xdebug.profiler_output_dir="<AMP home\tmp>"
    ```

* Get your phpinfo() output (for example with `php -i > phpinfo.txt`)
* Visit the [XDebug checker](http://xdebug.org/wizard.php), copy your phpinfo() output and follow the instructions

 
