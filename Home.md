# About
Classic Loot Manager is intended to be a robust Loot Tracking and awarding tool for guilds. It's designed to supersede old WoW Classic DKP AddOns and their derivatives and solves its biggest pain points by focusing on optimal communication and storage. CLM implements Event Sourcing and MVC programming models to achieve those targets. All data is synchronised automatically.

# Basic Concepts

## Point Systems
Classic Loot Manager currently supports:
* DKP

## Additional point systems are planned:
* SK (Suicide Kings)
* Roll based (/random)
* EPGP

## Profiles and Rosters
Each player/character needs to have his profile created within the AddOn (once). This allows for alt -> main linking and access control lists. Rosters are the central element of the addon. They can represent different teams or phases of the game. Each of them has a separate Player, point standings and configuration pool.

## Raid Management and Auctioning
For the auctioning and awarding items to work, the trusted player needs to initialize a raid first. This locks the raid to that person and makes him the auctioneer. It's advised that the auctioneer is a Raid Assist, Raid Leader or Master Looter. Initializing raid allows also auto-handling of features like an auto-point award for bonuses (On-Time, Interval, End of Raid, Boss kill).

## ACL (Access Control List)
There are four levels of access. Most important are Manager (full) and Assistant (limited).
* Manager is a player with guild rank allowing writing officer notes.
* Assistant is a player with guild rank allowing reading officer notes.
* Guild Master always has full rights.
* Rest of the players are called untrusted.

## Synchronisation
Data synchronisation occurs automatically, starting from the newest to oldest data, whenever any trusted player is online. Only missing data is transmitted. This is achieved by announcing only information about what data users have and trusted players responding with missing entries. This mechanism is achieved by using lua-eventsourcing library co-developed for this AddOn.

## Configuration
Each roster has separate configuration located under ESC -> Interface -> AddOns -> Classic Loot Manager -> Rosters. This allows for multiple and very different teams to be running within the same guild and even at the same time.

## Conceptual flows

### First Time setup
1. Set appropriate ranks in guild ranks configuration: This is done through the standard World of Warcraft guild rankings function.
1. Create player profiles for specified ranks or levels
1. Create first rosters
1. Add a player to rosters
1. Award a player some points

### Raiding
1. Select the roster and initialize the raid
1. Raid
1. Kill bosses
1. Loot stuff
1. Auction the loot
1. Award auctioned loot
1. Give players the loot

***

# Getting Started
_Please note the following is under the assumption that you are either the **guild master** or an **officer** in your current guild._
Adding players to CLM or Roster Creation are **interchangeable** as the first steps. It's recommended you first create a roster.

## Create a Team Roster
1. In-game, access the **Configuration** screen by clicking the **minimap icon** and selecting **Configuration** 
1. Under the **Classic Loot Manager** list item, press the + to expand
1. Click on **Rosters**
1. Under **Roster Name**, type in your team name
1. Click on **Create**
1. You should see a list item created under the **Create** button in the name of your new team. Click on it
1. You've now created a team roster. Let's move onto adding players to CLM

## Adding Players to Classic Loot Manager
1. In-game, either through the **minimap icon** > **Profiles** or by typing **/clm profiles**, access the **Profiles** screen
   - If this is the first time you are performing this function, you should see a blank screen with no existing characters (including your own).
1. Add players by selecting options under the **Management** title. Let's discuss each option:
   - Ranks: This allows you to add players in your guild by guild rank
   - Minimum Level: This allows you to set a minimum level that players will be added by
   - Fill from Guild: Adds players from your guild in correspondence to the above two settings, Rank and Minimum Level
   - Fill from Raid Roster: Adds players from your current raid group in-game
   - Add Target: Adds the player you are currently targetting in-game
1. Once you've added players, you should see the list populated with player names. Please note, the **Spec** and **Main** columns will be empty. Additionally, **Rank** is based on guild rank.
1. You've now added players to CLM. Let's move onto adding players to a roster

## Adding Players to a Roster
1. In-game, either through the **minimap icon** > **Profiles** or by typing **/clm profiles**, access the **Profiles** screen
1. Assuming you've completed the above step successfully, you already have a screen full of names from guild members
1. To add a player to a roster, select one or more players from the list
1. Under the **Select Roster** label, from the dropdown box, select the **Roster** you would like to add players to
   - If this list is empty, you have not created a roster yet
1. Click on **Add to Roster** and accept the warning notification
1. Let's verify the players have successfully been added to the roster. Through the **minimap icon** > **Standings** or by typing **/clm standings**, access the **Standings** screen
1. At the top left-hand corner of the screen, ensure that you've selected the correct roster
1. You should see all the users in the list that you previously added to the roster.
1. You've now added players to a roster. Let's move onto your first raid and item auctioning

## Your First Raid and Item Auctioning/Bidding
### Creating a Raid Event
_You cannot auction or bid off an item without starting and joining a raid_
1. In-game, either through the **minimap icon** > **Raid** or by typing **/clm raid**, access the **Raid Manager** screen
1. Under **Raid Name**, type a name for the new raid event
1. Under **Select Roster**, select the roster associated with the raid event
1. Click on **Create Raid**
   - It's recommended you do this 15-30 minutes ahead of your raid event start time. Members of your raid team can join your raid through this screen also
1. You will automatically be notified to join the raid event you've just created
1. You now have a raid event however, it's not started. **You cannot auction or bid off items until the raid event has started**
1. At the appropriate time, **start the raid event** by right-clicking on the raid event in the **Raid Manager** screen and selecting **Start Selected Raid**
1. Players will be notified in-game that the raid event has started
1. You can now move onto auctioning an item

### Auctioning an Item
_Please note, if you are managing loot for your raid team, please ensure you are assistant and/or master looter_
_**Additionally, you cannot award loot during combat! Combat interferes with the auctioning window**_
1. Assuming you are part of a started raid event, from your inventory, **alt+click** an item
1. The Auctioning window will open. At this stage, the auction hasn't started and requires some input from you (unless preset earlier)
1. Optionally, add a note. This will be displayed to players in their bidding frame.
1. Set the value ranges of the item. For static pricing, assign the **base** and **max** prices identically.
1. Set the auction length.
1. Set the AntiSnipe timeframe
   - AntiSnipe is a function that adds additional auction time when a player submits a bid within the final few seconds of an auction. It's recommended you set this to 5 seconds
1. Click on **Start** to begin auctioning an item
1. As players make bids, you will see the bids filling the table at the bottom of the auctioning screen.
1. When the auction timeframe ends, CLM will announce the winner to the raid. You can then select them from the table and press **Award** to formally award the item and charge the player DKP.
1. You should now trade the item to the player. 
1. You've now auctioned an item. Move onto ending a raid

### Ending a Raid
_Please note, you must be inside of the raid to end a raid event. Do this before players leave the raid group to record who was present_
1. In-game, either through the **minimap icon** > **Raid** or by typing **/clm raid**, access the **Raid Manager** screen
1. At the appropriate time, **end the raid event** by right-clicking on the raid event in the **Raid Manager** screen and selecting **End Selected Raid**
1. Players will be notified that the raid event has ended

## Viewing DKP Standings
1. In-game, either through the **minimap icon** > **Standings** or by typing **/clm standings**, access the **Standings** screen
1. Under **Select Roster**, select the relevant team roster
1. Optionally, filter on roster members you specifically are interested in

## Viewing Loot History
_This list contains all loot assignment histories_
1. In-game, either through the **minimap icon** > **Loot History** or by typing **/clm loot**, access the **Loot History** screen
1. Under **Select Roster**, select the relevant team roster
1. Optionally, filter on a particular raid member by selecting a raid member from the **Select Player** dropdown

## Viewing Point History
_This list contains all DKP assignment histories including decay, manual adjustments, bonuses_
1. In-game, through the **minimap icon** > **Point History** access the **Point History** screen
1. Under **Select Roster**, select the relevant team roster
1. Optionally, filter on a particular raid member by selecting a raid member from the **Select Player** dropdown

## Perform a Manual DKP Award
There are a number of different types of DKP award reasons. Currently, these are just tags to make your DKP point history easier to navigate.
1. In-game, either through the **minimap icon** > **Standings** or by typing **/clm standings**, access the **Standings** screen
1. Under **Select Roster**, select the relevant team roster
1. Select one or more players you wish to modify the DKP of. Selecting no players will perform the action against all.
1. Under **Award DKP Value** set the value
   - positive or negative values are acceptable
1. Under **Reason**, select the reason
1. Click **Award**
1. Confirm the action through the notification

## Award Decay
1. In-game, either through the **minimap icon** > **Standings** or by typing **/clm standings**, access the **Standings** screen
1. Under **Select Roster**, select the relevant team roster
1. Select one or more players you wish to decay. Selecting no players will perform the action against all.
1. Under **Decay DKP %**, add the percentage amount you wish to decay by
1. Optionally, check the **Negatives** box if you also wish to decay players already in negative DKP
1. Click **Decay** to complete the action

## Undo Loot Assignment
_If performed after decay, will not correct decay calculations for the affected player_
1. In-game, either through the **minimap icon** > **Loot History** or by typing **/clm loot**, access the **Loot History** screen
1. Under **Select Roster**, select the relevant team roster
1. Right-Click the item assignment you wish to undo
1. Select **Remove Selected**

## Undo Point Assignment
1. In-game, through the **minimap icon** > **Point History** access the **Point History** screen
1. Under **Select Roster**, select the relevant team roster
1. Right-Click the point assignment you wish to undo
1. Select **Remove Selected**

# Features

## Implemented
* Multi-level Access Control
* Auto-magical synchronisation
* DKP system
* Point, roster and loot management
* Multiple rosters (teams) support
* Open, Closed and Vickrey bid systems
* Static and ascending price value systems
* Default item values per slot
* Item value overriding
* Auctioning and bidding (with anti-snipe protection)
* Raid management and auto-creating profiles and filling roster when initializing raid
* Multi-level logging for better issue handling
* Auctioning from bag and corpse
* Award item without auction through a slash command

## Missing/planned
* Zero-Sum Bank mode + inflation
* Weekly point hard-cap
* Auto-standby list (user to subscribe to it)
* All auto-dkp management during raid (on time / boss kill / interval / end bonuses)
* Boss kill bonus options configuration
* Naming and /clm command cleanup
* Better and more descriptive options
* Auto loot award for single winner (the only one highest bid)
* Auto award for Master Looter
* Player spec communication mechanism
* GUI fixes to be more content aware