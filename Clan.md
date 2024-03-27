# /Clan endpoint




## Clan object
``_id: string`` The primary key. \
``name: string ``The name of the clan. \
``tag: string `` The clan tag\
``gameCoins: number ``The amount of ingame currency the clan owns. \
``admin_ids: string[] `` A list of player ids that have admin permissions in the clan. \
``playerCount: number `` Number of players that have joined the clan. \
``itemCount: number ``The number of items a clan owns. \
``isOpen:boolean `` Value that dictates whether clan is public or not. 

## ``GET`` 
### ``/clan``
Returns a list of clan objects.
### ``/clan/id``
Returns the specified clan with the specified id in the path.

## ``POST``

### ``/clan``
creates a clan object from the contents of the body. doesnt create soulhome or stock documents.

### ``/clan/default``
creates a clan object from the contents of the body. also creates default stock,soulhome, and items for the clan to use.

### Body contents for Post
``name:string`` \
``tag: string `` \
``gameCoins: number `` \
``isOpen: boolean `` Optional. By default true. 

## ``PUT``

### ``/clan``
Updates the specified clan in body contents.

### Body contents for Put (everything is optional you only need to specify the _id and add the property to update)
``_id: string`` specify here the clan to update. \
``name:string`` \
``tag: string `` \
``gameCoins: number `` \
``isOpen: boolean ``  \
``admin_idsToAdd: string[]``Array of admins to add (player_id). \
``admin_idsToDelete: string[]`` Array of admins to remove (player_id). 

## ``DELETE``
Only owner or admin can delete clan.

``/clan/id``
Deletes the specified clan with the specified id in the path.




