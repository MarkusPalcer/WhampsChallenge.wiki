# Level 1: The first test

[[Level list](Level_List.md)] [[Next Level](Level_2.md)]

## Story

Full of energy you walk towards the entrance of the old mine. You know that since miners started going missing, they have been closed. Yet still they started to attract more and more brave people, wanting to enter them as a dare, some form of contest to see who made it furthest and who could make it back with the most riches.

As you approach the gate there is a booth with a big banner saying "Contestant registration".
You approach the booth and after waiting in line for a while it is finally your turn to get registered.

The man behind the booth looks you over from top to bottom.\
"So, you want to join the challenge?", he asks, "Haven't seen you here before."\
He looks at you again and continues: "Think you can make it? Well, before I let you enter the mines properly, you'll have to prove to me that you have what it takes."

You nod and he guides you through the entrance to a small room.\
"This is the first of three trials you will have to go through before you can finally enter the mines.", he explains, while the fire from the torch he is holding is the only light source in the room.

"So how does this work?", you ask. \
"Simple. We will lock you in this room, without a light source.", he starts explaining, "Then we'll throw in a gold coin and you have to find it." \
"That sounds doable.", you say. \ 
"Well, good luck then." \
That's the last thing you hear from him before the door closes and you're left in darkness.

## The challenge

Your agent will be in a room consisting of 5x5 fields. 
You will start out at a random location within this room. 
One of the fields of the room contains gold. 
As the room is dark you will only recognize the gold by seeing a faint glitter on the floor. If you run into a wall, you will feel a bump.

The goal is to find the gold and pick it up as fast as possible. You are eligible for the ranking if you submit two seeds where your agent gets a higher score than the sample agent.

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
- When you pick up the gold, you win the game, the returned perceptions will contain a `Win`
- When you run out of moves, you lose the game, the returned perceptions will contain a `Death`
- When the game ends, the number of moves left comprise your score

[[Level list](Level_List.md)] [[Next Level](Level_2.md)]