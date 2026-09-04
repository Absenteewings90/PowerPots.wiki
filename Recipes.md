# **_Tier 1_**

<img width="248" height="128" alt="image" src="https://github.com/user-attachments/assets/5d221b8e-d85d-4479-9ac6-6ca6a49b14a4" />

this take 3 gray concrete, 2 red concrete, 2 green concrete, 1 block of redstone, and 1 hopper botany pot.

**Recipe code**

###
        ShapedRecipeBuilder.shaped(RecipeCategory.MISC, ModBlocks.POWER_BLOCKS.get(0).get())
                .pattern("bbb")
                .pattern("rcr")
                .pattern("dad")
                .define('b', Items.GRAY_CONCRETE)
                .define('r', Items.RED_CONCRETE)
                .define('c', Items.FLOWER_POT)
                .define('d', Items.GREEN_CONCRETE)
                .define('a', Items.REDSTONE_BLOCK)
                .unlockedBy("has_flower_pot", has(Items.FLOWER_POT))
                .save(output);

# **_Tier 2_**

<img width="248" height="124" alt="image" src="https://github.com/user-attachments/assets/f54aa458-8732-48c1-bf08-1e1a316ede7d" />

this take 3 gray concrete, 2 red concrete, 2 block of lapis lazuli, 1 block of redstone, and 1 power pot Tier 1.

**Recipe code**

###
        ShapedRecipeBuilder.shaped(RecipeCategory.MISC, ModBlocks.POWER_BLOCKS.get(1).get())
                .pattern("bbb")
                .pattern("rcr")
                .pattern("dad")
                .define('b', Items.GRAY_CONCRETE)
                .define('r', Items.RED_CONCRETE)
                .define('c', ModBlocks.POWER_BLOCKS.get(0).get())
                .define('d', Items.LAPIS_BLOCK)
                .define('a', Items.REDSTONE_BLOCK)
                .unlockedBy("has_power_pot_1", has(ModBlocks.POWER_BLOCKS.get(0).get()))
                .save(output);`

# **_Tier 3_**

<img width="244" height="124" alt="image" src="https://github.com/user-attachments/assets/77c0be7d-8f4a-43e6-932a-c28cafa08815" />

This take 3 gray concrete, 2 red concrete, 2 block of Diamond, 1 block of redstone, and 1 power pot Tier 2.

**Recipe code**

###
        ShapedRecipeBuilder.shaped(RecipeCategory.MISC, ModBlocks.POWER_BLOCKS.get(2).get())
                .pattern("bbb")
                .pattern("rcr")
                .pattern("dad")
                .define('b', Items.GRAY_CONCRETE)
                .define('r', Items.RED_CONCRETE)
                .define('c', ModBlocks.POWER_BLOCKS.get(1).get())
                .define('d', Items.DIAMOND_BLOCK)
                .define('a', Items.REDSTONE_BLOCK)
                .unlockedBy("has_power_pot_2", has(ModBlocks.POWER_BLOCKS.get(1).get()))
                .save(output);`

# **_Tier 4_**

<img width="246" height="122" alt="image" src="https://github.com/user-attachments/assets/94280330-6916-4833-854b-ec68d465001f" />

This take 3 gray concrete, 2 red concrete, 2 block of Netherite, 1 block of redstone, and 1 power pot Tier 3.

**Recipe code**

###
        ShapedRecipeBuilder.shaped(RecipeCategory.MISC, ModBlocks.POWER_BLOCKS.get(3).get())
                .pattern("bbb")
                .pattern("rcr")
                .pattern("dad")
                .define('b', Items.GRAY_CONCRETE)
                .define('r', Items.RED_CONCRETE)
                .define('c', ModBlocks.POWER_BLOCKS.get(2).get())
                .define('d', Items.NETHERITE_BLOCK)
                .define('a', Items.REDSTONE_BLOCK)
                .unlockedBy("has_power_pot_3", has(ModBlocks.POWER_BLOCKS.get(2).get()))
                .save(output);`

# **_Tier 5_**

<img width="252" height="124" alt="image" src="https://github.com/user-attachments/assets/211b4c6c-2580-4e88-9442-e1ea786f4765" />

This take 3 gray concrete, 2 red concrete, 2 block of Netherite, 1 dragon egg, and 1 power pot Tier 4.

**Recipe code**

###
        ShapedRecipeBuilder.shaped(RecipeCategory.MISC, ModBlocks.POWER_BLOCKS.get(4).get())
                .pattern("bbb")
                .pattern("rcr")
                .pattern("dad")
                .define('b', Items.GRAY_CONCRETE)
                .define('r', Items.RED_CONCRETE)
                .define('c', ModBlocks.POWER_BLOCKS.get(3).get())
                .define('d', Items.NETHERITE_BLOCK)
                .define('a', Items.DRAGON_EGG)
                .unlockedBy("has_power_pot_4", has(ModBlocks.POWER_BLOCKS.get(3).get()))
                .save(output);`

# **_Speed Upgrade_**

<img width="246" height="126" alt="image" src="https://github.com/user-attachments/assets/7963be34-fdc7-4d8b-8d1c-2279511fd4fa" />

This takes 4 sugar, and 1 clock

**Recipe Code**

###
        ShapedRecipeBuilder.shaped(RecipeCategory.MISC, ModUpgrades.SPEED_UPGRADE.get())
                .pattern(" S ")
                .pattern("SCS")
                .pattern(" S ")
                .define('S', Items.SUGAR)
                .define('C', Items.CLOCK)
                .unlockedBy("has_clock", has(Items.CLOCK))
                .save(output);

# **_Output Upgrade_**

<img width="248" height="122" alt="image" src="https://github.com/user-attachments/assets/bdf757dc-5012-449d-82fb-49aa660f03c7" />

This takes 4 fermented spider eye, and 1 diamond

**Recipe Code**

###
        ShapedRecipeBuilder.shaped(RecipeCategory.MISC, ModUpgrades.OUTPUT_UPGRADE.get())
                .pattern(" F ")
                .pattern("FDF")
                .pattern(" F ")
                .define('F', Items.FERMENTED_SPIDER_EYE)
                .define('D', Items.DIAMOND)
                .unlockedBy("has_diamond", has(Items.DIAMOND))
                .save(output);

# **_Energy Upgrade_**

<img width="248" height="124" alt="image" src="https://github.com/user-attachments/assets/ff213009-bedc-4731-955d-69c1a5d9c315" />

this takes 4 redstone, and 1 glowstone dust

**Recipe Code**

###
        ShapedRecipeBuilder.shaped(RecipeCategory.MISC, ModUpgrades.ENERGY_UPGRADE.get())
                .pattern(" R ")
                .pattern("RGR")
                .pattern(" R ")
                .define('R', Items.REDSTONE)
                .define('G', Items.GLOWSTONE_DUST)
                .unlockedBy("has_redstone", has(Items.REDSTONE))
                .save(output);

# **_Fortune Upgrade_**

<img width="246" height="122" alt="image" src="https://github.com/user-attachments/assets/54f540b2-99b3-4fd0-9a72-8d456eb8730d" />

this takes 1 lapis lazuli, and 4 emerald

**Recipe Code**

###
        ShapedRecipeBuilder.shaped(RecipeCategory.MISC, ModUpgrades.FORTUNE_UPGRADE.get())
                .pattern(" E ")
                .pattern("ELE")
                .pattern(" E ")
                .define('E', Items.EMERALD)
                .define('L', Items.LAPIS_LAZULI)
                .unlockedBy("has_emerald", has(Items.EMERALD))
                .save(output);
