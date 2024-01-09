## Step 1:
Make sure you have `libRanks` _**installed**_ into the `virions` directory

## Step 2:
Add the path `use ClickedTran\libRanks\libRanks` to your `Main.php` file

```php
EXAMPLE:
<?php
namespace YourFile;
use ClickedTran\libRanks\libRanks;
// Paths of other plugins
```

## Step 3:
After performing step 2, add the following code to the `onEnable() : void` section of `Main.php`
**WARNING** The code below is _**required**_ for your plugin to be able to use `libRanks`
```php
libRanks::init();
libRanks::getProvider($this->getConfig()->get("rank"));
```
```php
Example:
...function onEnable() : void
{
   libRanks::init();
   libRanks::getProvider($this->getConfig()->get("rank"));
   // Everything in here
}
```

## Step 4
If you have completed the **REQUIRED** steps above, you should be able to use the `libRanks` virion. Steps like `give rank`, `remove rank`, ... I have put in <a href="https://www.github.com/ClickedTran/libRanks/blob/Master/README.md">README.md</a>, please see for clarity or you can continue watching in the wiki!
