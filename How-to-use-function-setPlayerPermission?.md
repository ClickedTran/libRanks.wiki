Like the function name, it is used to set privileges specific to that player
```php
Example:
if($this->rankProvider->getPlayerPermission($player) != "plugin.command.use"){
    $this->rankProvider->setPlayerPermission($player, "plugin.command.use");
}

OR

if($this->rankProvider->getPlayerPermission("ClickedTran") != "plugin.command.use"){
    $this->rankProvider->setPlayerPermission("ClickedTran", "plugin.command.use");
}
```
It's quite simple, right? 😉
