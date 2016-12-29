## [Home](Home) > [Test Plan](Test-Plan)

___

Some Cooking Items/Recipes don't work for varied reasons typically consisting of not incrementing either food or hunger bar. 

___

##Setup Test
1. Download or update the Cooking Module
2. Create a new world with only Cooking and it's dependencies activated
3. Check that the world is created and loads without crashes or hanging

___
##Portable Cooking Station
All the recipe testing requires a portable Cooking Station. In order to be properly set up for a recipe one must have a properly functioning and set up portable Cooking station. 
1. Spawn in the portable Cooking Station using ‘give portableCookingStation’.
2. Spawn in a bucket entering ‘give WorkstationCrafting:woodenbucket’. 
3. Fill the wooden bucket with water by right clicking on a water source. 
4. Spawn in some sticks through entering ‘give WorkstationCrafting:Stick’ multiple times or typing ‘give stick [number wanted]’
5. Right click with the portable Cooking Station in hand, then put the water in the slot that has the water meter to its right and six slots to its left. 
6. Then if the recipe one is testing requires a certain temperature the sticks might be necessary as fuel for a fire. 
	If so then put the sticks in the slot immediately under the water meter to reach the desired temperature.
7. To actually cook the item, one must click on the word that says cooking next to the fuel slot when the necessary ingredients are present in the six slots designated for them. 
___

##Cooking Recipe and Item Tests
Each cooking recipe has a subtly different test procedure but the majority is the same. In the below plan see the **cooking recipe’s specific section** for it's **Pre-Crafting** and **Post-Crafting** steps.  
A list of all cooking items names can be found in the source(TODO LINKY) and in game by running the command `listItems`. By typing this command one can see all the items available by module, so just scroll to the cooking module and all the available items will be there. 

1. Spawn in the required food for the recipe using `give [Name Of Cooking Item]`if there is a recipe for it. If not skip to number 6.
2. Verify it spawned in and that it's texture and name exist
3. Check the name and description for errors (eg, spelling)
4. Try to Crafting the recipe in the Portable Crafting Station in the *Pre-Crafting* steps 
5. Test that the recipe can be Craftingd to create food
6. One now verifies the item. If the recipe did not produce food, or if there was no recipe than also spawn it in, then try to spawn in the item to see if it works in the **Post-Crafting** steps.
7. You can set your hunger to be lower if your hunger is already at maximum to see it progress. 
8. You can also do a hungerCheck before and after consumption of eating food to see the difference by entering ‘hungerCheck’.


###Recipe: Apple Juice 

***Pre-Crafting***  

1. The recipe requires you to have 3 apples and 2 sugar with a temperature of at least 0.  
2. Crafting the Portable Cooking Station to make the apple juice.
3. The Apple Juice on consumption is supposed to fill your food bar by 1, and your fluid bar by 8. 

***Post-Crafting***
 
1. Attempt to drink the apple juice, whilst paying attention to both your food and fluid bar.  

###Recipe: Coconut Milk

***Pre-Crafting***

1. The recipe requires a temperature of at least 20 and a processed coconut. 
2. Crafting the Portable Cooking Station to make the Coconut Milk, and it should give you 2 Coconut Milk. 
3. It is supposed to fill your food bar by .3 and your fluids bar by 2 on consumption.


***Post-Crafting***

1. Attempt to drink the Coconut Milk, whilst paying attention to both your food and fluid bar.  

###Recipe: Orange Juice

***Pre-Crafting***

1. The recipe requires you to have 3 oranges, and 2 sugar with a temperature of at least 0. 
2. Crafting the Portable Cooking Station to make the Orange Juice. 
3. The Orange Juice on consumption is supposed to fill your food bar by 2, and your fluid bar by 7. 

**Post-Crafting***

1. Attempt to drink the orange juice, whilst paying attention to both your food and fluid bar.  

###Recipe: Peach Juice

***Pre-Crafting***

1. The recipe requires 2 peach, and 1 sugar with a temperature of at least 0. 
2. Crafting the portable Cooking Station to make the Peach Juice. 
3. The Peach Juice upon consumption is supposed to fill your food bar by 1, and your fluid bar by 8.

***Post-Crafting***

1. Attempt to drink the peach juice, whilst paying attention to both your food and fluid bar.  

###Recipe: Pineapple Juice

***Pre-Crafting*** 

1. The recipe requires a pineapple and 2 sugar with a temperature of at least 0. 
2. Crafting the portable Cooking Station to make the Pineapple Juice.
3. The Pineapple Juice upon consumption is supposed to increase the food bar by 2, and the fluid bar by 3. 

***Post-Crafting***

1. Attempt to drink the pineapple juice, whilst paying attention to both your food and fluid bar.  

###Recipe: Potato Salad

***Pre-Crafting***

1. The recipe requires 3 potatoes, 1 groundSalt, and 1 lemon with a temperature of at least 0.
2. Crafting the portable Cooking Station to make the potato salad.
3. The potato salad upon consumption is supposed to fill your food bar by 5. 

***Post-Crafting***

1. Attempt to eat the potato salad, whilst paying attention to your food bar.  

###Recipe: Guacamole

***Pre-Crafting***

1. The recipe requires an avocado, 2 cooking salt, and 2 lemons with a temperature of at least 0. 
2. Crafting the portable Cooking Station to make the Guacamole. 
3. The Guacamole upon consumption is supposed to fill your food bar by 6 and your fluids bar by 2.

***Post-Crafting***

1. Attempt to eat the Guacamole, whilst paying attention to both your food and fluid bar.  

###Recipe: Fruit Salad

***Pre-Crafting***

1. The recipe requires an apple, an avocado, a lemon, a mango, a peach, a pear, and a kiwi with a temperature of at least 0. 
2. Crafting the portable Cooking Station to make the fruit salad.
3. The fruit salad upon consumption is supposed to fill your food bar by 8. 

***Post-Crafting***

1. Attempt to eat the Fruit Salad, whilst paying attention to both your food bar.  

###Recipe: Coconut Processed

***Pre-Crafting***

1. The recipe requires a singular coconut with a required temperature of at least 0.
2. Crafting the portable Cooking Station to make the Coconut Processed.
3. Confirm if the recipe is functional in creating a coconut processed.

###Recipe: Coconut Meat

***Pre-Crafting***

1. The recipe requires 1 coconut processed with a temperature of at least 0. 
2. Crafting the portable Cooking Station to make two Coconut Meat.
3. The Coconut Meat upon consumption is supposed to fill your food bar by 3 and your fluid bar by .3.  

***Post-Crafting***

1. Attempt to eat the coconut meat, whilst paying attention to both your food and fluid bar.  

###Recipe: Apple Pie

***Pre-Crafting***

1. The recipe requires 1 flour, 1 sugar, and 5 apples with a temperature of at least 200.  
2. Crafting the portable Cooking Station to make the Apple Pie.
3. The Apple Pie upon consumption is supposed to fill your food bar by 5 and your fluid bar by 1. 

***Post-Crafting***

1. Attempt to eat the apple pie, whilst paying attention to both your food and fluid bar.  

###Recipe: Banana Bread

***Pre-Crafting***

1. The recipe requires 1 flour, 1 sugar, 3 banana, and 1 chocolate with a temperature of at least 200. 
2. Crafting the portable Cooking Station to make the Banana bread. 
3. The Banana Bread is supposed to fill your food bar by 3. 

***Post-Crafting***

1. Attempt to eat the banana bread, whilst paying attention to your food bar.  

###Recipe: Boiled Egg.

***Pre-Crafting***

1. The recipe requires an egg and a temperature of at least 100.
2. Crafting the portable Cooking Station to make the boiled egg. 
3. The Boiled Egg is supposed to fill your food bar by 2. 

***Post-Crafting***

1. Attempt to eat the boiled egg, whilst paying attention to your food bar.  

###Recipe: Bread

***Pre-Crafting***

1. The recipe requires 1 flour and 1 salt with a temperature of at least 200. 
2. Crafting the portable Cooking Station to make the bread.
3. The Bread is supposed to fill your food bar by 5.

***Post-Crafting***

1. Attempt to eat the bread, whilst paying attention to your food bar. 

###Recipe: Cake

***Pre-Crafting***

1. The recipe requires 1 flour, 1 sugar, 2 eggs, 1 butter, and 1 chocolate with a temperature of at least 200. 
2. Crafting the portable Cooking Station to make the cake.
3. The Cake is supposed to fill your food bar by 5. 

***Post-Crafting***

1. Attempt to eat the cake, whilst paying attention to your food bar. 

###Recipe: Cooked Bean

***Pre-Crafting***

1. The recipe requires 1 bean, 1 onion, 1 tomato, 1 salt, and a minimum temperature of 150.
2. Crafting the portable Cooking Station to make the Cooked Bean.
3. The Cooked Bean is supposed to fill your food bar by 4 and fluid bar by 2. 

***Post-Crafting***

1. Attempt to eat the cooked bean, whilst paying attention to both your food and fluid bar. 

###Recipe: Cooked Brown Rice

***Pre-Crafting***

1. The recipe requires brown rice and a minimum temperature of 90. 
2. Crafting the portable Cooking Station to make the Cooked Brown Rice.
3. The Cooked Brown Rice is supposed to fill your food bar by 2.5 and your fluid bar by 1. 

***Post-Crafting***

1. Attempt to eat the cooked brown rice, whilst paying attention to both your food and fluid bar. 

### Recipe: Cooked Corn

***Pre-Crafting***
1. The recipe requires 1 corn with a temperature of at least 90.
2. Crafting the Portable Cooking Station to make the Cooked Corn, and it should give you 1 Cooked Corn.
3. It is supposed to fill your food bar by 1.0 and your fluid bar by 1.0 on consumption.

***Post-Crafting***

1. Attempt to eat the cooked corn, whilst paying attention to both your food and fluid bar. 

### Recipe: Cooked Kale

***Pre-Crafting***
1. The recipe requires 1 kale with a temperature of at least 100.
2. Crafting the Portable Cooking Station to make the Cooked Kale, and it should give you 1 Cooked Kale.
3. It is supposed to fill your food bar by 2.0 and your fluid bar by 1.2 on consumption.

***Post-Crafting***

1. Attempt to eat the kale, whilst paying attention to both your food and fluid bar. 

### Recipe: Cooked Onion

***Pre-Crafting***
1. The recipe requires 1 onion with a temperature of at least 100.
2. Crafting the Portable Cooking Station to make the Cooked Onion, and it should give you 1 Cooked Onion.
3. It is supposed to fill your food bar by 1.0 and your fluid bar by 0.0 on consumption.

***Post-Crafting***

1. Attempt to eat the cooked onion, whilst paying attention to both your food and fluid bar. 

### Recipe: Cooked Radish

***Pre-Crafting***
1. The recipe requires 1 radish with a temperature of at least 100.
2. Crafting the Portable Cooking Station to make the Cooked Radish, and it should give you 1 Cooked Radish.
3. It is supposed to fill your food bar by 1.0 and your fluid bar by 1.0 on consumption.

***Post-Crafting***

1. Attempt to eat the cooked radish, whilst paying attention to both your food and fluid bar. 

### Recipe: Cooked Rice

***Pre-Crafting***
1. The recipe requires 1 white rice with a temperature of at least 90.
2. Crafting the Portable Cooking Station to make the Cooked Rice, and it should give you 1 Cooked Rice.
3. It is supposed to fill your food bar by 2.0 and your fluid bar by 1.0 on consumption.

***Post-Crafting***

1. Attempt to eat the cooked rice, whilst paying attention to both your food and fluid bar. 

### Recipe: Cooked Turnip

***Pre-Crafting***
1. The recipe requires 1 turnip with a temperature of at least 100.
2. Crafting the Portable Cooking Station to make the Cooked Turnip, and it should give you 1 Cooked Turnip.
3. It is supposed to fill your food bar by 1.0 and your fluid bar by 1.0 on consumption.

***Post-Crafting***

1. Attempt to eat the cooked turnip, whilst paying attention to both your food and fluid bar. 

### Recipe: Cookie

***Pre-Crafting***
1. The recipe requires 1 flour,1 chocolate, with a temperature of at least 200.
2. Crafting the Portable Cooking Station to make the Cookie, and it should give you 1 Cookie.
3. It is supposed to fill your food bar by 3.0 and your fluid bar by 0.0 on consumption.

***Post-Crafting***

1. Attempt to eat the cookie, whilst paying attention to your food bar. 

### Recipe: Lemon Tea

***Pre-Crafting***
1. The recipe requires 1 lemon with a temperature of at least 100.
2. Crafting the Portable Cooking Station to make the Lemon Tea, and it should give you 1 Lemon Tea.
3. It is supposed to fill your food bar by 0.1 and your fluid bar by 2.0 on consumption.

***Post-Crafting***

1. Attempt to drink the lemon tea, whilst paying attention to both your food and fluid bar. 

### Recipe: Omelette

***Pre-Crafting***
1. The recipe requires 2 eggs,1 onion,1 tomato,1 salt, with a temperature of at least 200.
2. Crafting the Portable Cooking Station to make the Omelette, and it should give you 1 Omelette.
3. It is supposed to fill your food bar by 5.0 and your fluid bar by 0.0 on consumption.

***Post-Crafting***

1. Attempt to eat the omelette, whilst paying attention to your food bar. 

### Recipe: Peach Pie

***Pre-Crafting***
1. The recipe requires 1 flour,1 sugar,5 peachs, with a temperature of at least 200.
2. Crafting the Portable Cooking Station to make the Peach Pie, and it should give you 1 Peach Pie.
3. It is supposed to fill your food bar by 5.0 and your fluid bar by 1.0 on consumption.

***Post-Crafting***

1. Attempt to eat the peach pie, whilst paying attention to both your food and fluid bar. 

### Recipe: Pecan Pie

***Pre-Crafting***
1. The recipe requires 1 flour,1 sugar,5 pecans, with a temperature of at least 200.
2. Crafting the Portable Cooking Station to make the Pecan Pie, and it should give you 1 Pecan Pie.
3. It is supposed to fill your food bar by 0.0 and your fluid bar by 0.0 on consumption.

***Post-Crafting***

1. Attempt to eat the pecan pie, whilst paying attention to your food bar. 

### Recipe: Pineapple Pie

***Pre-Crafting***
1. The recipe requires 1 flour,1 sugar,5 pineapples, with a temperature of at least 200.
2. Crafting the Portable Cooking Station to make the Pineapple Pie, and it should give you 1 Pineapple Pie.
3. It is supposed to fill your food bar by 5.0 and your fluid bar by 2.0 on consumption.

***Post-Crafting***

1. Attempt to eat the pineapple pie, whilst paying attention to both your food and fluid bar. 

### Recipe: Pumpkin Pie

***Pre-Crafting***
1. The recipe requires 1 flour,1 sugar,1 Pumpkin, with a temperature of at least 200.
2. Crafting the Portable Cooking Station to make the Pumpkin Pie, and it should give you 1 Pumpkin Pie.
3. It is supposed to fill your food bar by 7.0 and your fluid bar by 0.5 on consumption.

***Post-Crafting***

1. Attempt to eat the pumpkin pie, whilst paying attention to both your food and fluid bar. 

### Recipe: Raisin Bread

***Pre-Crafting***
1. The recipe requires 1 flour, 1 salt, 5 raisin with a temperature of at least 200.
2. Crafting the Portable Cooking Station to make the Raisin Bread, and it should give you 1 Raisin Bread.
3. It is supposed to fill your food bar by 5.0 and your fluid bar by 1.0 on consumption.

***Post-Crafting***

1. Attempt to eat the raisin bread, whilst paying attention to both your food and fluid bar. 

### Recipe: Ramen

***Pre-Crafting***
1. The recipe requires 4 flour,1 salt,1 butter, with a temperature of at least 100.
2. Crafting the Portable Cooking Station to make the Ramen, and it should give you 1 Ramen.
3. It is supposed to fill your food bar by 4.0 and your fluid bar by 1.0 on consumption.

***Post-Crafting***

1. Attempt to eat the ramen, whilst paying attention to both your food and fluid bar. 

### Recipe: Roast Potatoes

***Pre-Crafting***
1. The recipe requires 1 butter,3 potatos, with a temperature of at least 180.
2. Crafting the Portable Cooking Station to make the Roast Potatoes, and it should give you 1 Roast Potatoes.
3. It is supposed to fill your food bar by 4.0 and your fluid bar by 0.0 on consumption.

***Post-Crafting***

1. Attempt to eat the roast potatoes, whilst paying attention to your food bar. 

### Recipe: Sautéed Apples

***Pre-Crafting***
1. The recipe requires 1 flour,1 brown sugar,5 apples, with a temperature of at least 200.
2. Crafting the Portable Cooking Station to make the Sautéed Apples, and it should give you 1 Sautéed Apples.
3. It is supposed to fill your food bar by 3.0 and your fluid bar by 1.0 on consumption.

***Post-Crafting***

1. Attempt to eat the sautéed apple, whilst paying attention to both your food and fluid bar. 

### Food Item: Chocolate Cupcake

***Pre-Crafting***

1. It is supposed to fill your food bar by 3.0 and your fluid bar by 0.0 on consumption.

***Post-Crafting***

1. Attempt to eat the chocolate cupcake, whilst paying attention to your food bar. 

### Food Item: Cream Cupcake

***Pre-Crafting***

1. It is supposed to fill your food bar by 3.0 and your fluid bar by 0.0 on consumption.

***Post-Crafting***

1. Attempt to eat the cream cupcake, whilst paying attention to your food bar. 

### Food Item: Apple

***Pre-Crafting***

1. It is supposed to fill your food bar by 1.5 and your fluid bar by 1.0 on consumption.

***Post-Crafting***

1. Attempt to eat the apple, whilst paying attention to both your food and fluid bar. 

### Food Item: Avocado

***Pre-Crafting***

1. It is supposed to fill your food bar by 2.0 and your fluid bar by -0.5 on consumption.

***Post-Crafting***

1. Attempt to eat the avocado, whilst paying attention to both your food and fluid bar. 

### Food Item: Banana

***Pre-Crafting***

1. It is supposed to fill your food bar by 2.1 and your fluid bar by 1.0 on consumption.

***Post-Crafting***

1. Attempt to eat the banana, whilst paying attention to both your food and fluid bar. 

### Food Item: Butter

***Pre-Crafting***

1. It is supposed to fill your food bar by 0.2 and your fluid bar by 0.2 on consumption.

***Post-Crafting***

1. Attempt to eat the butter, whilst paying attention to both your food and fluid bar. 

### Food Item: Chocolate

***Pre-Crafting***

1. It is supposed to fill your food bar by 1.0 and your fluid bar by 0.0 on consumption.

***Post-Crafting***

1. Attempt to eat the chocolate, whilst paying attention to your food bar. 

### Food Item: Egg

***Pre-Crafting***

1. It is supposed to fill your food bar by 1.0 and your fluid bar by 0.0 on consumption.

***Post-Crafting***

1. Attempt to eat the egg, whilst paying attention to your food bar. 

### Food Item: Grape

***Pre-Crafting***

1. It is supposed to fill your food bar by 0.7 and your fluid bar by 0.5 on consumption.

***Post-Crafting***

1. Attempt to eat the grape, whilst paying attention to both your food and fluid bar. 

### Food Item: Jam

***Pre-Crafting***

1. It is supposed to fill your food bar by 0.5 and your fluid bar by 0.5 on consumption.

***Post-Crafting***

1. Attempt to eat the jam, whilst paying attention to both your food and fluid bar. 

### Food Item: Kiwi

***Pre-Crafting***

1. It is supposed to fill your food bar by 0.5 and your fluid bar by 2.0 on consumption.

***Post-Crafting***

1. Attempt to eat the kiwi, whilst paying attention to both your food and fluid bar. 

### Food Item: Lemon

***Pre-Crafting***

1. It is supposed to fill your food bar by 0.7 and your fluid bar by 0.5 on consumption.

***Post-Crafting***

1. Attempt to eat the lemon, whilst paying attention to both your food and fluid bar. 

### Food Item: Lime

***Pre-Crafting***

1. It is supposed to fill your food bar by 0.7 and your fluid bar by 0.5 on consumption.

***Post-Crafting***

1. Attempt to eat the lime, whilst paying attention to both your food and fluid bar. 

### Food Item: Mango

***Pre-Crafting***

1. It is supposed to fill your food bar by 2.0 and your fluid bar by 1.0 on consumption.

***Post-Crafting***
 
1. Attempt to eat the mango, whilst paying attention to both your food and fluid bar. 

### Food Item: Orange

***Pre-Crafting***

1. It is supposed to fill your food bar by 1.0 and your fluid bar by 2.0 on consumption.

***Post-Crafting***
 
1. Attempt to eat the orange, whilst paying attention to both your food and fluid bar. 

### Food Item: Peach

***Pre-Crafting***

1. It is supposed to fill your food bar by 1.2 and your fluid bar by 1.5 on consumption.

***Post-Crafting***
 
1. Attempt to eat the peach, whilst paying attention to both your food and fluid bar.

### Food Item: Pear

***Pre-Crafting***

1. It is supposed to fill your food bar by 1.0 and your fluid bar by 1.1 on consumption.

***Post-Crafting***
 
1. Attempt to eat the pear, whilst paying attention to both your food and fluid bar. 

### Food Item: Pineapple

***Pre-Crafting***

1. It is supposed to fill your food bar by 1.0 and your fluid bar by 1.2 on consumption.

***Post-Crafting***
 
1. Attempt to eat the pineapple, whilst paying attention to both your food and fluid bar. 

### Food Item: Pomegranate

***Pre-Crafting***

1. It is supposed to fill your food bar by 3.0 and your fluid bar by 2.0 on consumption.

***Post-Crafting***
 
1. Attempt to eat the pomegranate, whilst paying attention to both your food and fluid bar. 

### Food Item: Pumpkin

***Pre-Crafting***

1. It is supposed to fill your food bar by 2.5 and your fluid bar by 0.5 on consumption.

***Post-Crafting***
 
1. Attempt to eat the pumpkin, whilst paying attention to both your food and fluid bar. 

### Food Item: Raisin

***Pre-Crafting***

1. It is supposed to fill your food bar by 0.5 and your fluid bar by 0.0 on consumption.

***Post-Crafting***
 
1. Attempt to eat the raisin, whilst paying attention to your food bar. 

### Food Item: Salt

***Pre-Crafting***

1. It is supposed to fill your food bar by 0.1 and your fluid bar by -0.2 on consumption.

***Post-Crafting***
 
1. Attempt to eat the salt, whilst paying attention to both your food and fluid bar. 

### Food Item: Star Fruit

***Pre-Crafting***

1. It is supposed to fill your food bar by 3.0 and your fluid bar by 2.0 on consumption.

***Post-Crafting***
 
1. Attempt to eat the Star Fruit, whilst paying attention to both your food and fluid bar. 

### Food Item: Bean

***Pre-Crafting***

1. It is supposed to fill your food bar by 0.5 and your fluid bar by 0.0 on consumption.

***Post-Crafting***
 
1. Attempt to eat the bean, whilst paying attention to your food bar. 

### Food Item: Cabbage

***Pre-Crafting***

1. It is supposed to fill your food bar by 0.7 and your fluid bar by 0.0 on consumption.

***Post-Crafting***
 
1. Attempt to eat the cabbage, whilst paying attention to your food bar. 

### Food Item: Carrot

***Pre-Crafting***

1. It is supposed to fill your food bar by 3.0 and your fluid bar by 0.0 on consumption.

***Post-Crafting***
 
1. Attempt to eat the carrot, whilst paying attention to your food bar. 

### Food Item: Green Bell Pepper

***Pre-Crafting***

1. It is supposed to fill your food bar by 1.5 and your fluid bar by 1.0 on consumption.

***Post-Crafting***
 
1. Attempt to eat the green bell pepper, whilst paying attention to both your food and fluid bar. 

### Food Item: Kale

***Pre-Crafting***

1. It is supposed to fill your food bar by 0.7 and your fluid bar by 0.0 on consumption.

***Post-Crafting***
 
1. Attempt to eat the kale, whilst paying attention to your food bar. 

### Food Item: Lettuce

***Pre-Crafting***

1. It is supposed to fill your food bar by 2.0 and your fluid bar by 1.0 on consumption.

***Post-Crafting***

1. Attempt to eat the lettuce, whilst paying attention to both your food and fluid bar. 

### Food Item: Maize

***Pre-Crafting***

1. It is supposed to fill your food bar by 4.0 and your fluid bar by 1.0 on consumption.

***Post-Crafting***
 
1. Attempt to eat the maize, whilst paying attention to both your food and fluid bar. 

### Food Item: Potato

***Pre-Crafting***

1. It is supposed to fill your food bar by 0.6 and your fluid bar by 0.0 on consumption.

***Post-Crafting***
 
1. Attempt to eat the potato, whilst paying attention to your food bar. 

### Food Item: Red Bell Pepper

***Pre-Crafting***

1. It is supposed to fill your food bar by 1.5 and your fluid bar by 1.0 on consumption.

***Post-Crafting***
 
1. Attempt to eat the red bell pepper, whilst paying attention to both your food and fluid bar. 

### Food Item: Red Mushroom

***Pre-Crafting***

1. It is supposed to fill your food bar by 2.0 and your fluid bar by 0.0 on consumption.

***Post-Crafting***
 
1. Attempt to eat the red mushroom, whilst paying attention to your food bar. 

### Food Item: Tomato

***Pre-Crafting***

1. It is supposed to fill your food bar by 2.0 and your fluid bar by 2.0 on consumption.

***Post-Crafting***

1. Attempt to eat the tomato, whilst paying attention to both your food and fluid bar. 

### Food Item: Yellow Bell Pepper

***Pre-Crafting***

1. It is supposed to fill your food bar by 1.5 and your fluid bar by 1.0 on consumption.

***Post-Crafting***
 
1. Attempt to eat the yellow bell pepper, whilst paying attention to both your food and fluid bar. 
