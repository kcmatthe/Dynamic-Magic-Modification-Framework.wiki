Welcome to the Dynamic-Magic-Modification-Framework wiki!

This documentation will walk you through creating JSON configuration files and SKSE plugins to utilize Dynamic Magic Modification Framework (DMMF). DMMF allows properties of spells to be modified dynamically at the moment of casting. This means that things like charge time, spell cost, spell magnitude, resource used for casting, and the spell itself can be changed when a spell cast is initiated. By defining conditions, these changes only happen when you want. For example, the changes can be limited to just effect certain actors (player included), certain spells, certain schools, etc. 

For now, mod authors can interact with DMMF in two way: JSON configuration files and their own SKSE plugins. 

The easiest way will likely be by created one or more JSON configuration files. These will be read upon game start up. As long as you understand JSON formatting (or at least follow the examples provided later in the wiki) you can make and use these config files.

The other option is by using the DMMF_API header in your SKSE plugins. Though more complicated (as you will need to be able to write and SKSE plugin) this does theoretically allow for more complex interactions. It also means settings can be changed while actively playing the game by utilizing things like an MCM menu.

Please continue onto the other pages to learn more about constructing JSON files and utilizing the SKSE plugin API.