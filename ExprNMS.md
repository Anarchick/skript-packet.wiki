Get the NMS (net.minecraft.server) from a convertible object or invert

`NMS (of|from) %location/block/blockdata/itemtype/itemstack/material/slot/biome/entity/world/datawatcher/vector/string%`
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
| %datawatcher%   | TODO                    |                   |  
| %vector%        | Vec3D                   |                   |
| %string%        | extends IChatBaseComponent |                | 	

`(convert|wrap) [from NMS] %object%`
| INPUT NMS       | OUTPUT BUKKIT           | More informations |
| :---            |:---                     |:---               |
| BlockPosition   | Location                |                   |
| Block           | Material                |                   |
| IBlockData      | extends BlockData       |                   |
| ItemStack       | ItemStack               |                   |
| Entity          | extends Entity          |                   |
| WorldServer     | World                   |                   |
| Vec3D           | Vector                  |                   |
| Chunk           | Chunk                   | Not possible with mc 1.20+ |
| TODO            | String                  |                   |
| *IntList        | Skript Integers         | *Not NMS          |
| *Vector3F       | Vector                  | *Not NMS          |