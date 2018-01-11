This class aims towards easy File-oriented stuff.  

## sizeToBinary(int $bytes, array $units [, int $precision = 2])
This function (though its name does not suggest this) is used to convert bytes to a more human-readable format.  
Divides the given amount of bytes by `1024`.   

### Example Usage
```php

$totalBytes = 1572864;
$units = array("KiB","MiB","GiB","TiB");
echo $FinlayDaG33k->Files->sizeToBinary($totalBytes,$units,2);
```

```php
1.5 GiB
```

## sizeToSI(int $bytes, array $units [, int $precision = 2])
Does the same as `sizeToBinary()`, but instead of dividing by `1024`, it divides by `1000`.

### Example Usage
```php

$totalBytes = 1572864;
$units = array("KB","MB","GB","TB");
echo $FinlayDaG33k->Files->sizeToSI($totalBytes,$units,2);
```

```php
1.57 GB
```
