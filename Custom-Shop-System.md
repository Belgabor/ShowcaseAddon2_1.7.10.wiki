_Work in progress_

This is a brief instruction to the MCEconomy2 custom shop system in ShowcaseAddon2.

The system is inspired by the shop implementation in SextiarySector2. Every shop you configure adds a shop card to the mod that you can insert into a custom shop block (currently there is only one, the Classic Custom Shop). There is also a default shop that opens if there is no card inserted.

# How to get started
Set ```customShops``` to ```true``` in ```DCsShowcase.cfg``` and start the game once. This will generate all the necessary subfolders in you ```config``` folder:

    config
    |-Showcase
      |-textures
      |-lang

To add a shop, make a configuration file (```*.cfg```) in the ```Showcase``` folder. The name will become the internal id of the shop so it is recommended to use only letters and numbers in the name, no spaces or special characters. Do not put anything inside the file, the mod will preload it with defaults and examples when you start it next. The comments added should be enough explanation on the parameters inside.

There is two special preloads you can trigger:

1. The ```default``` shop. The shop with the id ```default``` is used when there is no card inserted into a shop block. It will be preloaded with all shop cards from the other shops you defined.
2. Mod shops. If you use the mod id from any mod as a shop id it will be preloaded with all blocks and items from the mod. This is **not failsafe** and you will almost certainly need to edit the list. It is generated without any regard to whether a block or item is actually regularly attainable in the game without cheating, so there may be blocks and/or items sold that do nothing or even crash the game. Even if the item is attainable, it may lack internal information necessary to make it work properly. **You've been warned.**

The preload will only trigger if the product list property (currently there is only the `main` list) is completely missing from the configuration file, just emptying it is not enough.

# Advanced possibilities
## Textures
You can use your own textures for the shop card and the screen on the shop block. Add your textures in `png` format in the `textures` folder. The names are `<shop id>_card.png` for the shop card and `<shop id>_screen.png` for the screen respectively. So, for example, if your shop is `myshop.cfg` you would need to call them `myshop_card.png` and `myshop_screen.png`.

You can also override the screen texture for the default shop this way.

## Translations
You can add translations for the name of the shop cards in the `lang` folder. The format is the usual Minecraft translations format, so for example you'll need a file called `en_US.lang` for the default English language setting. The property for the shop card name is called `item.defeatedcrow.shopcard.<shop id>.name`, so keeping with the example above, you'll need a line like this in the `.lang` file:

    item.defeatedcrow.shopcard.myshop.name=My Fabulous Shop Card

You can also add translations for the shop name. To do this, set the `name` property in you shop's `cfg` file to a translation moniker (e.g. `myshops.myshop.name`) and define it in the `lang` file. Technically you could also use the name there, but that may case issues elsewhere. Note that if you do this you'll also want to set a translation for the shop card as the default card name is based on the `name` property in the config file.