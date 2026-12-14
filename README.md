# Unreal Engine Blueprints Intermediate

A third-person inventory demo built with Blueprints in Unreal Engine 5.9. Pick up a potion, a hatchet or a book and use it from the inventory. Each item type has its own behavior.

![Character with an equipped item](Docs/02-Equipment.png)

## Run the project

Install Git LFS and Unreal Engine 5.9. Clone the repository with the following commands.

```sh
git lfs install
git clone https://github.com/GavdzinskyiVeacheslav/UE_Blueprints_Intermediate.git
cd UE_Blueprints_Intermediate
git lfs pull
```

Open **Blueprints_2.uproject** in Unreal Editor. The default level is **ThirdPersonMap**. Press **Alt + P** to play.

## Explore the Blueprints

- **Content/_Main/Blueprints/BP_ItemMaster** handles pickup interactions. The book, hatchet and potion are separate item Blueprints.
- **Content/_Main/Structures/S_ItemStructure** and **Content/_Main/Enums/E_ItemType** define item data and categories.
- **Content/ThirdPerson/Blueprints/BP_ThirdPersonCharacter** adds items to the inventory and routes the UseItem event to ConsumeItem, EquipItem or ReadItem.
- **Content/_Main/Widgets/W_Main_Widget** displays the inventory and handles item selection.

![UseItem function in BP_ThirdPersonCharacter](Docs/03-UseItem.png)
