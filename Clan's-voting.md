# /ClanVote endpoint

## ClanVote 

``clan_id: string `` The clan voting. \
``itemToBuy_id: string`` The item _id received from the shop endpoint. \
``positiveVotes: number`` The amount of positive votes submitted. \
``negativeVotes: number`` The amount of negative votes submitted. \
``startingTime: number`` The time of the votes creation. \
``shop_id: string`` The _id of the target shop. \
``_id: string`` _id identifier of the vote.

## ``GET``

### ``/ClanVote``
Returns a list of ongoing votes.
### ``/ClanVote/id``
Returns the specified vote in the path.


## ``POST`` 

### ``/clanvote``
Creates a new vote with the body contents.

### Body contents. 

``clan_id: string`` The clan voting. \
``itemToBuy_id: string`` The item _id received from the shop endpoint.\
``votingTime: number`` The time limit for voting in milliseconds. \
``shop_id: string`` The _id of the target shop.


## ``PUT``

### ``/clanvote``
Updates the vote in question

### body contents.

``_id: string`` The _id of the vote. \
``vote: boolean`` The vote of the player. \
``player_id: string`` _id of the voter