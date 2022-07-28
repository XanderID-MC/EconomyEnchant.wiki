Here are the general instructing for **developers** who want to add Enchantment to Shop.<br/>
This Wiki Inspired By Repositories [Scorehud](https://github.com/Ifera/ScoreHud/wiki/).

### Step 1

Make a new PHP file for registring Enchantment Compatible.<br/><br/>
For this tutorial I would be using a PiggyCustomEnchant Plugin, make a file called `PiggyCustomEnchant.php`. And adding a `namespace`. It could be any of your choice.

```php
namespace MulqiGaming64\EconomyEnchant\Enchant;
```

### Step 2

Now define the name and main file location of the Enchant class<br/>
Class must be extends to \MulqiGaming64\EconomyEnchant\Manager\Enchantment\Enchant

```php
namespace MulqiGaming64\EconomyEnchant\Enchant;

use pocketmine\item\Item;

use MulqiGaming64\EconomyEnchant\Manager\Enchantment\Enchant;
use DaPigGuy\PiggyCustomEnchants\utils\Utils;
use DaPigGuy\PiggyCustomEnchants\enchants\CustomEnchant;

class PiggyCustomEnchant extends Enchant{}
```

### Step 3

Now we will make Function isCompatibleWith with argument $enchant and $item

```php
namespace MulqiGaming64\EconomyEnchant\Enchant;

use pocketmine\item\Item;

use MulqiGaming64\EconomyEnchant\Manager\Enchantment\Enchant;
use DaPigGuy\PiggyCustomEnchants\utils\Utils;
use DaPigGuy\PiggyCustomEnchants\enchants\CustomEnchant;

class PiggyCustomEnchant extends Enchant{

	public function __construct(){
		// I'm alone here :)
	}
	
	/** 
	 * $enchant is Enchantment
	 * @param Item $item
	 */
	public function isCompatibleWith($enchant, Item $item): bool{
		return Utils::itemMatchesItemType($item, $enchant->getItemType()); // This for identify Enchantment Compatible with Item
	}
}
```

### Step 4

Registering a Enchantment I'm here to give an example with Enchant AutoRepair

```php
namespace MulqiGaming64\EconomyEnchant;

use pocketmine\plugin\PluginBase;

use DaPigGuy\PiggyCustomEnchants\CustomEnchantManager;
use MulqiGaming64\EconomyEnchant\Manager\EnchantManager;
use MulqiGaming64\EconomyEnchant\Enchant\PiggyCustomEnchant; // Class What was made

class EconomyEnchant extends PluginBase{

	public function onEnable(): void{
		$enchant = CustomEnchantManager::getEnchantmentByName("AutoRepair");
		// Argument 1 is Id name for Enchantment
		// Argument 2 is Display name for Enchantment in GUI or Form
		// Argument 3 is Price the Enchantment
		// Argument 4 is The enchantment
		// Argument 5 is The class that was made
		EnchantManager::register("autorepair", "Auto Repair", 1000, $enchant, PiggyCustomEnchant::class);
	}
}
```

### Step 5

Your Enchant is now complete to Register on EconomyEnchant Shop. Simple wasn't it? <br/>