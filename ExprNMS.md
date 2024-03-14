:

NMS (of|from) %location/block/itemtype/itemstack/material/biome/entity/world/datawatcher/vector%:
| INPUT BUKKIT    | OUTPUT NMS              | More informations |
| :---            |:---                     |:---               |
| %location%      | BlockPosition           |                   | 
| %block%         | IBlockData              |                   | 
| %block data%    | IBlockData              |                   | 
| %itemtype%      | IBlockData              | Only if it's a block, air otherwise | 
| %itemstack%     | ItemStack               |                   | 
| %material%      | ItemStack               |                   |  
| %slot%          | ItemStack               |                   |  
| %biome%         | Integer                 |                   |  
| %entity%        | Entity                  |                   |  
| %world%         | WorldServer             |                   |  
| %datawatcher%   | ddfd                    |                   |  
| %vector%        | Vec3D                   |                   |
| %string%        | IChatBaseComponent      |                   | 	

(convert|wrap) [from NMS] %object%