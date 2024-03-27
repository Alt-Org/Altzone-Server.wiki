# /Clan/Join endpoint




## JoinRequest object
``_id: string`` The primary key. \
``clan_id: string ``The clan that you are joining. \
``player_id: string`` The joining players _id. \
``join_message: string ``A short message for joining the clan. \
``accepted:boolean `` whether player has been accepted to join the clan. 

## ``GET`` 
### ``/clan/join``
Returns a list of join requests that are pending.


## ``POST``

### ``/clan/join``
allows you to join a clan immediately. if clan is private it stores the object as a joinrequest and waits for someone in the clan to accept it.


### Body contents for Post
``clan_id:string`` \
``player_id:string `` \
``join_message: string ``Optional. required for joining private clans 


## ``PUT``

### ``/clan/join``
Updates the specified joinRequest using body contents.

### Body contents for Put 
``_id: string`` specify here the request to update. \
``accepted:boolean`` ``true`` adds the requester to the clan. ``false`` rejects it. \
the request is deleted on update.

## ``DELETE``

### ``/Clan/join/player_id``
removes the player from their current clan





