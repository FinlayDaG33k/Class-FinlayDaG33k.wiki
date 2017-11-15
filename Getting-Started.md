# Getting Started
This class is a modular system containing some handy functions that I've created over time.  
These functions are to be found in several of my projects, so in order to save time I created this system.  
At the time of writing this Wiki, no module is dependent on one and another, so feel free to mix and match as you please.  
In order to get started, all you have to do is the following (note that this might change in future versions):

```php
require('FinlayDaG33k.class.php');
$FinlayDaG33k = new FinlayDaG33k;
```

After you've done that, the class will automagically load any module that is in the `/modules` folder.  
Please do note that it will **only** load files that are using the `.fdg.php` extension.
