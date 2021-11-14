# Overview
There are several steps to adding an item to Pasta Water.
1. Define the item data
2. Define the item texture
3. Define the item interactable

# 1. Define the item data
## Item definitions data table
All of **Pasta Water's** items are defined in an [Unreal Engine Data Table](https://docs.unrealengine.com/4.27/en-US/InteractiveExperiences/DataDriven/). 

The main data table for items is stored in the content path **Content/PastaWater/Assets/DataTables/Item Definitions**.

![image](https://user-images.githubusercontent.com/77520670/141670231-5488fdcd-d00f-4622-a02f-92987ae8e19a.png)

*Figure 1: **Item Definitions** data table in the content explorer*

## Defining a new item
The structure in the data table is defined by the struct **FItem**, which currently holds these properties:
- Id : String id of an item. This will be matched against the item's texture and blueprint.
- Name : Display name of an item. This will be the item's name in the player inventory.
- Max Stack Quantity : Max stack quantity. Determines how much of an item can exist in a single item stack.6

![image](https://user-images.githubusercontent.com/77520670/141670273-86176ba5-891f-429a-ad2f-977ca299ac48.png)
