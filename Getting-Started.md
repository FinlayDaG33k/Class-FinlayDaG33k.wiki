This class is a modular system containing some handy functions that I've created over time.  
These functions are to be found in several of my projects, so in order to save time I created this system.  
At the time of writing this Wiki, no module is dependent on one and another, so feel free to mix and match as you please.  
In order to get started, all you have to do is include the main class (note that this might change in future versions):

```php
require('FinlayDaG33k.class.php');
```
It's simple as that!  
The class has been build so that it will automagically load itself into the `$FinlayDaG33k` variable!  


After you've done that, the class will automagically load any module that is in the `/modules` folder.  
Please do note that it will **only** load files that are using the `.fdg.php` extension.

All code examples on the wiki assume that you've already included the `FinlayDaG33k.class.php` file in your script.