## Packages  
### entities  
- Entity: Objekt im Spiel, das Position, Geschwindigkeit, Name, Lebenspunkte und eine Textur besitzt. Von EntityManager verwaltet.
- EntityManager: Enthält und verwaltet alle Entities, bis auf den lokalen Spieler.
- Player: Erbt von Entity, wird nur als lokaler Spieler verwendet, enthält den Code für die Bewegung und Kollision und ein Inventar.
### gui  
- BaseGui: Abstrakte Klasse als Grundlage für alle anderern Guis.
- ChestGui: Zusatz-Gui zur InventoryGui, die beim Öffnen von Kisten verwendet wird.
- CraftGui: Zusatz-Gui zur InventoryGui, die beim Craften verwendet wird.
- GuiManager: Enthält und verwaltet die Guis und die Hotbar, und leitet die Benutzereingaben zur derzeit aktiven Gui um.
- Hotbar: Zeigt die ersten 10 ItemStacks des Inventar, die der Spieler benutzen kann.
- InventoryGui: Zeigt das Inventar des Spielers mithilfe vieler ItemStackGuis und lässt ihn je nach aktueller Aktion craften oder Kisten anzeigen.
- ItemStackGui: Zeigt einen einzelnen ItemStack, mit Item-Textur und -Anzahl
### items  
- Inventory: Enthält mehrere ItemStacks und Funktionen um ItemStacks hinzuzufügen, herauszunehmen und zu tauschen.
- Item: Enthält die Attribute eines Items und statisch alle Items.
- ItemStack: Enthält ein Item und eine Anzahl und Funktionen um Items hinzuzufügen und wegzunehmen.
- Recipe: Enthält die Definition eines Rezepts und statisch alle Rezepte.
### net  
- Network
- OfflinePlayers
- TerrafyingClient
- TerrafyingServer
### screens  
- DeathScreen
- GameScreen
- LoadingScreen
- MainMenuScreen
- NewMapScreen
- OptionsScreen
- PauseScreen
### util  
- Log
- Options
- SimplexNoise
- Vector2i
### world
- Block
- Chunk
- LoaderSaver
- Map
- MapGenerator
- ServerWorld
- World