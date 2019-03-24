# Level 3: Meet the Whamps

[[Previous Level](Level_2.md)] [[Level list](Level_List.md)] 

## Story

"Congratulations", the guy says as he opens the door for you.\
You smile. "Can I now finally enter the mines?", you ask.\
"There's one more tutorial to clear.", the guy replies.\
"What is it?", you ask.\
"You need to face the Whamps."

After an awkward silence he opens the door to the next room an hand you a bow and an arrow.\
"Here, you need this.", he says before locking you in again.

## The challenge

- Your agent will be in a room consisting of 5x5 fields. 
- You will start out at a random location within this room. 
- One of the fields of the room contains gold. 
- As the room is dark you will only recognize the gold by seeing a faint glitter on the floor. 
- Two of the fields contain a trap.
- If you're standing next to the trap, you'll notice a wind.
- If you run into the trap, it will kill you.
- If you run into a wall, you will feel a bump.
- One of the fields contains the Whamps.
- If you're standing next to the Whamps, you'll notice its stench.
- If you run into the whamps, it will eat you.

The goal is to find the gold and pick it up as fast as possible, avoiding the traps *and the Whamps*. You are eligible for the ranking if you submit two seeds where your agent gets a higher score than the sample agent.

## Technical view

From a technical view the first level looks as follows:

### Actions

_Note:_ Only the tutorial levels will list all the actions as the world gets more and more complex with each level. Future levels will only list the changes in this section.

You have only three possible actions: `Move`, `Pickup` and `Shoot`. All actions return a `Result` which is described later.

#### The action `Move`

The action `Move` is used to move onto an adjacent field.

##### Parameters

- Direction\
  Marks the direction of the movement. \
  One of `North`, `East`, `South` or `West`.

#### The action `Pickup`

The action `Pickup` will pick up the gold if it is on the same field than you are.

#### The action `Shoot`

The action `Shoot` will shoot an arrow in the given direction. The arrow flies until it either hits the monster, resulting in a `Scream` or the wall. If you try to shoot an arrow without having one, you'll only hear the `Twang` of your bowstring.

##### Parameters

- Direction\
  Marks the direction of the shot. \
  One of `North`, `East`, `South` or `West`.

### Result

_Note:_ Only the tutorial levels will describe the full result as the world gets more and more complex with each level. Future levels will only list the changes in this section.

The result to each action contains the following fields:

- `MovesLeft`\
  The number of moves you have left until the game ends with a failure
- `Perceptions`\
  An array of perceptions that describe the world to you.
- `HasArrow`\
  Tells you if you still have the arrow

The following perceptions are possible:

- `Bump` \
  You just ran into a wall (i.e. you tried to move outside the 5x5 map). Your position remained unchanged.
- `Glitter` \
  You're on the field with the gold. Pick it up to win the game
- `Wind` \
  Exactly one of the fields adjacent to the field you're standing on is a trap.
- `Stench`\
  Exactly one of the fields adjacent to the field you're standing on has the Whamps on it.
- `Scream`\
  You just killed the Whamps. The field it was on is now safe.
- `Twang`\
  You tried to shoot your arrow but you didn't have one.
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
- When one of the adjacent fields contains a trap, the returned perceptions will contain a `Wind`
- It is guaranteed that the traps are placed in a way that no more than one trap generates a `Wind` perception for any given field
- *When one of the adjacent fields contains the Whamps, the returned perceptions will contain a `Stench`.*
- *It is guaranteed that only one Whamps inhabits the game.*
- When you pick up the gold, you win the game with the number of moves left being your score, the returned perceptions will contain a `Win`
- When you run out of moves, you lose the game with a score of 0, the returned perceptions will contain a `Death`
- When you step on one of the traps *or on the Whamps*, you lose the game with a score of -1, the returned perceptions will contain a `Death`


[[Previous Level](Level_2.md)] [[Level list](Level_List.md)] 