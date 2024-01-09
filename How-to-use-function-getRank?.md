### The simplest way
```php
$player->sendMessage("Your Rank: ".$this->rankProvider->getRank($player));

or

$player->sendMessage("ClickedTran's Rank: ".$this->rankProvider->getRank("ClickedTran"));

```
If you're wondering why it's just like that, this function simply checks to see what rank that player has.