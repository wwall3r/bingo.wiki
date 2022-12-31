# Schema

Generated using DBeaver
![Public Schema](./public_schema.png)

# Tables

## boards
A user's instance of a game. A board has randomly selected options from the game's objectives.
* FOREIGN KEY from user_id to user_profiles.id to get the display name.

## boards_completions
Association table between tables boards and completions.

## completion_states
The states allowed for completions. Enumeration values.

## completions
The state of an objective for a user's board.
* FOREIGN KEY from state to completion_states.label for enumeration mapping
* FOREIGN KEY from objective_id to objectives.id for the label and description.


## games
The game instance. A user creates a game and specifies the objectives and invites users.

## games_boards
Association table between tables games and boards. 

## games_objectives
Association table between tables games and objectives.

## games_users
The audience of a game. Those that are able to create of view boards.
* FOREIGN KEY role_id to roles to get the user's roles for the game.
* FOREIGN KEY user_id to user_profiles to add a user to the game.

## objectives
Objectives describe something that needs to be completed on a board for a game.

## roles
Contains all the role definition in the system.

## tags
Provides a means for categorizing objectives with a simple label.

## tags_objectives
Association table between tables tags and objectives.

## user_profiles
A user's public information.
* FOREIGN KEY role_id to roles.id to get the user's system role.
* id maps to the security schema users.id - When a new user is created a default user_profile is created.




