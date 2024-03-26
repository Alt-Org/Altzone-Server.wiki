# The /ItemShop endpoint

```GET/id and GET```\
returns a itemShop object or a list of them. 

The shop object has the following properties.

``name: String`` The name of the Shop.  \
``items: ShopItem[] `` The items currently for sale. \
``lastRestock: number`` When shop was last refreshed. In unix epoch time. \
``_id: string `` the primary key of the document. 
## The ShopItem object

``item_id: string `` _id of the item for sale. \
``isInVoting: boolean `` whether item is already being voted for by another clan. \
``isSold: boolean `` is true when item has been already sold \
``vote_id: string`` only exists if the item in question is in voting




