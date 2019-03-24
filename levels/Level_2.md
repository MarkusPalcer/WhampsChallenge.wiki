# Level 2: It's getting dangerous

[[Previous Level](Level_1.md)] [[Level list](Level_List.md)] [[Next Level](Level_3.md)]

## Story

"Okay, so you can find your way in darkness.", the guy from the booth says as he lets you out of the room. 
He takes the gold out of your hands and comments it with "We'll be needing this for the next newbie."
Then he leads you a bit further down the hall to another room, which looks pretty much like the first one. 

"Another test?", you ask.\
The guy just laughs. "It'd be foolish if we let everyone who can navigate their way in the dark into the mines."\
"So, what is it this time?", you ask.\
"Oh, the mines are dangerous. We want to make sure you'll be able to handle dangers, so the next test will confront you with one of the dangers.", he explains.\
"Only one?", you ask.\
"Yeah.", he replies, "We don't want to throw you into something you can't handle."\
You sigh and nod. "Okay, what kind of dangers am I facing?"\
The guy opens the door. 
"The next room contains trap doors which you can't see.", he explains.\
"So how am I gonna avoid them?", you ask.\
"Trust your senses!"\
That's the last the guy says before he locks you in the dark room.

## The challenge

Your agent will be in a room consisting of 5x5 fields. 
You will start out at a random location within this room. 
One of the fields of the room contains gold. 
As the room is dark you will only recognize the gold by seeing a faint glitter on the floor. 
*Two of the fields contain a trap.*
*If you're standing next to the trap, you'll notice a wind.*
*If you run into a wall, you will feel a bump.*

The goal is to find the gold and pick it up as fast as possible, *avoiding the traps*. You are eligible for the ranking if you submit two seeds where your agent gets a higher score than the sample agent.

## Technical view

From a technical view the first level looks as follows:

### Actions

_Note:_ Only the tutorial levels will list all the actions as the world gets more and more complex with each level. Future levels will only list the changes in this section.

You have only two possible actions: `Move` and `Pickup`. Both actions return a `Result` which is described later.

#### The action `Move`

The action `Move` is used to move onto an adjacent field.

##### Parameters

- Direction\
  Marks the direction of the movement. \
  One of `North`, `East`, `South` or `West`.

#### The action `Pickup`

The action `Pickup` will pick up the gold if it is on the same field than you are.

### Result

_Note:_ Only the tutorial levels will describe the full result as the world gets more and more complex with each level. Future levels will only list the changes in this section.

The result to each action contains the following fields:

- `MovesLeft`\
  The number of moves you have left until the game ends with a failure
- `Perceptions`\
  An array of perceptions that describe the world to you.

The following perceptions are possible:

- `Bump` \
  You just ran into a wall (i.e. you tried to move outside the 5x5 map). Your position remained unchanged.
- `Glitter` \
  You're on the field with the gold. Pick it up to win the game
- `Wind` \
  *Exactly one of the fields adjacent to the field you're standing on is a trap.*
- `Win` \
  You just won the game.\
  Please break out of all loops you are currently in to cleanly exit.
- `Death` \
  You ran out of moves without picking up the gold. \
  Please break out of all loops you are currently in to cleanly exit.

### Business rules

_Note:_ Only the tutorial levels will list all the business rules of the world as the world gets more and more complex with each level. Future levels will only list the changes in this section.

These are the business rules which are logically applied in this order:

- The field you start on is guaranteed to be free of any perceptions
- When you try to move outside of the map, the returned perceptions will contain a `Bump`
- When the field you are on contains the gold, the returned perceptions will contain a `Glitter`
- *When one of the adjacent fields contains a trap, the returned perceptions will contain a `Wind`*
- *It is guaranteed that the traps are placed in a way that no more than one trap generates a `Wind` perception for any given field*
- When you pick up the gold, you win the game *with the number of moves left being your score*, the returned perceptions will contain a `Win`
- When you run out of moves, *you lose the game with a score of 0*, the returned perceptions will contain a `Death`
- *When you step on one of the traps, you lose the game with a score of -1, the returned perceptions will contain a `Death`*

[[Previous Level](Level_1.md)] [[Level list](Level_List.md)] [[Next Level](Level_3.md)]