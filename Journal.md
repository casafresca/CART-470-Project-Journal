## Wednesday Team Meeting September 17

On Wednesday, our team focused on developing a set of questions to better understand the requirements and expectations for the **CART 415 Large Crowd Game Project**.

We reviewed the initial project brief and identified several areas that needed clarification, including:

- The purpose of using **phones and QR codes**
- How players would connect to the game
- The expected number of simultaneous players
- Whether the experience would be **web-based, software-based, online, or offline**

We also discussed different gameplay possibilities, such as:

- Each player controlling their own character
- Everyone controlling a shared character
- Using individual usernames or character designs
- Deciding whether the experience should have a clear beginning and end or run continuously

Another important part of our discussion was the project's **physical and artistic direction**. We considered questions such as how large the projected display would be, whether the project would be designed specifically for the classroom or a larger exhibition space, and how much of the project the CART 415 students would be expected to implement.

# Journal Entry: Brainstorming Game Ideas

On Wednesday, September 23, we met with our client, Jonathan, to clarify whether the project would be a demo for CART 415 students or a game they would continue developing. We learned that the students would build on the game, so our goal is to create a prototype for CART 415.

Our first step is to brainstorm possible game concepts. At our next class, each team member will present their ideas, and we’ll discuss how to select and combine them.

We also began organizing different possible approaches to player connection and gameplay, including **QR codes, join codes, smartphone controllers, motion controls**, and experiences that do not require phones.

Overall, our work on Wednesday focused on identifying the project's major uncertainties and preparing questions that would help us better understand **Jonathan's vision** before proposing specific solutions.

# Game Ideas

## 1. Hold the Item

A multiplayer arena game where players compete to hold a special item for a set amount of time. One player starts with the item, while everyone else tries to knock it loose, steal it, or disrupt the holder. Whoever holds the item long enough wins.

**Possible features:** The item could grant temporary powers, arenas could have hazards, and players could use defensive or disruptive abilities.

## 2. Multiplayer Crossing Challenge

A large-scale take on *Frogger* or *Crossy Road*. Players race across a dangerous course filled with moving obstacles, gaps, and hazards. They can bump into or block one another to slow their rivals down.

**Goal:** Travel farther than anyone else before getting knocked out or running out of time.

**Possible features:** The course could change as players progress, with new hazards appearing and temporary paths opening or closing.

## 3. Big Ball Soccer

Players are divided randomly into two teams and try to push a giant ball into the opposing team’s goal. Anyone can join, allowing the teams to grow very large.

**Goal:** Work together to move the ball across the field and score before the other team does.

**Possible features:** Add power-ups, obstacles, or special roles that help players defend, attack, or control the ball.

## 4. Choose Your Path Adventure

Players experience a shared adventure by voting on what the main character should do at key moments. The option with the most votes determines what happens next, so the group shapes the story together.

**Possible features:** Choices could lead to branching paths, unexpected consequences, puzzles, or encounters that require teamwork.

## 5. Tower-Building Jenga

Players work together to build the tallest possible tower by pushing or placing brick blocks. Each move could make the structure less stable, turning the building process into a giant multiplayer Jenga game.

**Goal:** Keep the tower standing while making it as tall as possible. If it collapses, the players restart.

**Possible features:** Players could take turns, compete to make risky moves, or earn points for adding blocks without causing a collapse.

## 6. Grand War

A large-scale team battle inspired by games like *Worms*. Players join one of two teams on a destructible battlefield and use different weapons or abilities to outplay the opposing side.

**Goal:** Defeat the other team through strategy, teamwork, and well-timed attacks.

**Possible features:** The battlefield could change during the match, and players could choose different weapons, classes, or tactics.

## 7. Giant Boss Raid

A cooperative boss battle where a large group of players joins an ever-growing party to take down one enormous creature. Players need to coordinate their attacks, avoid the boss’s abilities, and support one another.

**Goal:** Defeat the boss before the party is overwhelmed.

**Possible features:** The boss could have multiple phases, weak points, and attacks that require players to work together or split into groups.

# Multiplayer Game Concept Development

**Date:** October 6, 2026

## Overview

During this stage of the project, I focused on developing and evaluating several possible concepts for the large-crowd multiplayer game. The main goal was to explore how different gameplay ideas could take advantage of a large and unpredictable number of players joining and leaving the game through their smartphones.

## Multiplayer Concepts

I developed four main multiplayer concepts:

1. **Tower-Building Jenga Game**
2. **Giant Ball Soccer / Giant Puck Hockey**
3. **Multiplayer Goalie Challenge**
4. **Dynamic Maze Game**

For each concept, I explored how players would connect to the game using a **QR code**, how the gameplay would change depending on the number of active players, and how players could interact with one another within a shared environment.

## Player Count as a Gameplay Mechanic

A major idea that emerged from this process was treating the **number of players as a gameplay mechanic rather than simply a technical limitation**.

For example:

- In the **Jenga concept**, having too few players makes managing the blocks difficult, while having too many players creates coordination and collision problems.
- In the **giant ball or puck concept**, the number of players directly influences which team has control over the object.
- In the **goalie challenge**, more players create more opportunities to score while also increasing the amount of chaos on the field.
- In the **maze concept**, the number of players could potentially influence how the environment changes.

This helped establish the idea that the game should not necessarily require a fixed number of players. Instead, the game could adapt to the number of people participating.

## Gameplay, Connectivity, and Technical Evaluation

After developing these concepts, I compared their **gameplay, connectivity, and technical advantages and disadvantages**.

Some of the main challenges I identified were:

- Network synchronization
- Physics calculations
- Player collisions
- Team imbalance
- Excessive chaos
- Managing players joining and leaving
- Handling disconnected players
- Keeping the game understandable for new players

This evaluation helped me identify which parts of each concept could become difficult to implement and which mechanics could make the multiplayer experience more engaging.

## Potential Solutions

I then explored potential solutions to these problems. Rather than trying to completely eliminate the chaos created by large numbers of players, I considered ways to make the chaos part of the intended gameplay.

Some potential solutions included:

- Dynamically adjusting difficulty based on player count
- Simplifying physics calculations
- Limiting the number of active objects
- Using cooldowns for player abilities
- Allowing players to switch teams
- Dynamically changing the game environment
- Scaling the number of objects or events based on the number of players
- Allowing eliminated players to continue participating through alternative mechanics, such as the ghost system in the maze concept

## Reflection

Overall, this work helped me better understand the relationship between **multiplayer design, player count, connectivity, and technical limitations**.

Instead of designing a game around a fixed number of players, I am exploring how the game itself can adapt to the crowd. The unpredictable nature of a large multiplayer environment can become an important part of the experience rather than something that needs to be completely controlled.

A key design principle that came out of this process is:

> **The game should adapt to the crowd rather than requiring the crowd to adapt to the game. ****

## Next Steps

Next, I will compare the four concepts more closely and determine which idea best fits the large-crowd exhibition environment. I need to consider which concept best balances **fun gameplay, accessibility, connectivity, and technical feasibility**.



# Game Development Log & Reflection Journal

**Project:** Gameplay Prototypes for Client Demonstration  
**Prototypes:** 2D Arcade Soccer & Infinite Tower Physics  
**Engine & Tooling:** Unity 6 (6000.3.5f1 LTS) | C# Scripting | Unity 2D Physics Engine  
**Role:** Gameplay Programmer & Designer  
**Purpose:** Explore and demonstrate potential gameplay mechanics to teammates in preparation for a client presentation.

## 1. Project Overview & Objectives

During this development session, I created two gameplay prototypes to explore potential directions for our team's large-crowd multiplayer game project. The objective was to build small, functional demonstrations of different gameplay ideas to present to my teammates. These prototypes would help us evaluate mechanics, discuss feasibility, and decide which concepts were worth presenting to our client.

The prototype explored a top-down, 2D arcade soccer game featuring player movement, ball possession, shooting, bouncing physics, and an AI-controlled goalkeeper. The second prototype explored an infinite vertical tower game featuring procedural platform generation, block pickup and throwing, and physics-based platform placement.

Rather than developing two complete games, I focused on implementing their core interactions so that my teammates could experience the gameplay ideas directly instead of relying exclusively on verbal explanations or written concepts. Building these prototypes also let me explore technical challenges for each idea, including collision handling, physics stability, procedural generation, and responsive player controls.

The prototypes served as exploratory tools for our team's design process. By making the mechanics playable, I could demonstrate how different gameplay systems might work in practice and provide a stronger foundation for discussing potential directions with our client.

## 2. Prototype Development & Technical Exploration

### A. 2D Arcade Soccer Prototype

The arcade soccer prototype explored a fast-paced, physics-driven multiplayer experience. I implemented player movement, automatic ball possession, impulse-based shooting, high-bounciness collisions, and a predictive goalkeeper AI.

The ball attaches to the player through a designated `BallHoldPosition` object and switches between a possession state and an independent physics state when kicked. Pressing Space launches the ball based on the player's movement or facing direction. I also configured physics materials to create energetic rebounds off the arena boundaries and developed a goalkeeper that predicts where the ball will intersect the goal line.

These mechanics allowed me to demonstrate the basic feel of controlling a player, shooting a ball, and interacting with an environment governed by arcade-style physics. The prototype also helped me identify technical considerations that could affect gameplay, such as maintaining responsive controls, preventing high-speed collision issues, and keeping the goalkeeper stable during impacts.

### B. Infinite Tower Physics Prototype

The infinite tower prototype explored a different gameplay direction centred on vertical movement, object manipulation, and physics-based construction. I implemented a procedural platform generator that creates new platforms as the player progresses upward. In contrast, the player can pick up nearby blocks, carry them, and throw or place them within the environment. I also developed collision checks to ensure that blocks lock into place when landing on platform surfaces rather than attaching incorrectly to their sides.

This prototype let me demonstrate how players might interact with a continuously expanding environment and manipulate physical objects as part of gameplay. It also revealed technical challenges related to procedural ground object overlap, stable platform collisions, and predictable throwing mechanics.

## 3. Reflection: Prototyping for Team Collaboration

The main value of these prototypes was not producing finished products, but giving my team something tangible to evaluate as we explored gameplay possibilities for our client project. By implementing the core mechanics, I could communicate ideas through playable examples and help the team move from abstract concepts toward practical demonstrations.

Developing the prototypes also helped me investigate the technical feasibility of different mechanics before committing to a particular direction. For example, the soccer prototype required me to manage ball possession, collision behaviour, and goalkeeper movement. In contrast, the tower prototype required me to solve problems involving procedural generation, object manipulation, and platform stability. Working through these challenges gave me useful insight into the implementation effort and potential limitations of each concept.

Another important aspect of this work was supporting team discussion and preparation for the client demonstration. The prototypes could serve as starting points for evaluating which mechanics were most interesting, technically achievable, and adaptable to the project's broader goals.

Overall, this process reinforced the value of rapid prototyping during game design. A prototype doesn't need to include every planned feature to be useful. By focusing on a small set of representative mechanics, I could create demonstrations that helped my teammates visualize and discuss alternatives and make more informed decisions about the project's direction.

## 4. Next Steps

- [ ] Present prototypes to my team and gather feedback on the mechanics.
- [ ] Identify which elements best support the team's overall game concept and client requirements.
- [ ] Discuss the strengths, limitations, and technical feasibility of each gameplay direction, producing findings based on team feedback.
- [ ] Prepare a focused demonstration for the client that communicates the selected gameplay ideas clearly.

## 5. Conclusion

These two prototypes were exploratory gameplay demonstrations to support team collaboration and prepare for a client presentation. The arcade soccer prototype investigated fast-paced movement and physics-driven ball interactions, while the infinite tower prototype explored procedural generation, object manipulation, and platform-based gameplay.

By building functional examples of these mechanics, I gave the team concrete material to evaluate potential game concepts. The process also helped me identify technical challenges early and better understand what it takes to implement different gameplay systems. Ultimately, the prototyping and discussion helped us determine which gameplay directions were worth exploring further with our client.

# Development Journal: Strawberry Mosaic Maze Prototype

## Goal
For this prototype, I wanted to create a player character that could move through a maze, collect coloured blocks, and use them to fill in the strawberry mosaic in the middle.

## Work Completed
The maze and strawberry started as one image. Gameplay was added so the player could interact with the design:

- Move through the maze using WASD or the arrow keys.
- Pick up colored blocks by pressing **E**.
- Place blocks on nearby strawberry tiles by clicking them.
- Fill a tile only when the block matches its required colour.
- Track progress toward completing all **62 mosaic tiles**.

The player also received a simple eye-based appearance to make the character easier to identify.

## Testing and Progress
The code compiled successfully, and checks confirmed that all strawberry tiles and collectible block locations were reachable. The prototype still needs playtesting in Unity to check how movement, block collection, and placement feel during gameplay.

## Screen Recordings for the Group PowerPoint
I also recorded this prototype and the other two Unity prototypes I created to help complete our group PowerPoint. These recordings showed how each prototype worked and communicated the interactions more clearly than screenshots alone.

## Reflection
This work developed the maze from a static image into an interactive collection and colour-matching prototype. The next step is to playtest the experience and improve the controls and visual feedback where needed.

# Reflective Journal: Team BEACH’s CART 470 Presentation

I contributed to my team's CART 470 presentation, which focused on an exhibition game intended for a large audience. I considered how to explain the game effectively to people unfamiliar with it. After working on the concept for an extended period, it can be challenging to recognize what information newcomers require. For our presentation, this required careful consideration of how to communicate participant roles and how to join the activity in a crowded setting.

Collaborating with Team BEACH prompted me to reflect on how each member’s contributions integrated into the overall presentation. I appreciated the opportunity to support my teammates and participate in the development process. In the future, I would recommend conducting a practice session in which one individual assumes the perspective of someone unfamiliar with the project. The questions raised during this exercise could help identify areas that need clearer explanation before the final presentation.

# Development Journal — Strawberry Mosaic Arena

## From a maze to a game about making paths

Our original concept was a maze where players collected colored blocks to complete a strawberry mosaic. We developed that idea into a game where players push blocks and carve their own routes. I replaced the built-in paths with diggable walls and added coloured pockets where blocks spawn. Now players have to plan where to dig and leave enough room to get behind a block when they want to turn it.

Our mosaic has 62 tiles. A block snaps into place when it reaches an empty tile of the same colour. Players can push a pink block across green tiles to reach a pink spot deeper in the strawberry. I also added a dark steel border with yellow rails to make the walls that cannot be dug easy to recognize.

## Adding hazards players can react to

We wanted players to make decisions under pressure while carving paths and moving blocks. I added hidden mines that start a three-second countdown when uncovered. A red warning marks the blast area, giving players time to escape or push a block to safety. If a player gets caught, they return to the start. Destroyed blocks return to their pockets, and completed mosaic tiles stay filled.

I also added a hidden trap room with a moving buzz saw and a laser that warns players before firing. Players can time their crossing or carve a route around the room.

## Preparing our arena for a shared screen

Our goal is for everyone to play together on one screen. The wider arena made the full map easier to fit, but the game pieces became harder to see. I added adjustable zoom, a full-map view, and a minimap. I also fixed a movement issue where the next tile step could start before the current animation finished, causing the character to jump.

We moved from numbered spawn slots to a communal starting area with reusable entry positions. To help players find each other, I added stable player IDs, colour-coded markers, and a searchable player list. Selecting **Locate** highlights a player without moving the shared camera.

## Reflection

Our single-player prototype now feels good to play. The main design lesson from this stage was that giving players more room to explore also makes them easier to lose on a shared screen. The minimap and player list give us two ways to address that. The tracking logic passed checks with 96 simulated entries. Our next step is to connect multiplayer and see how well those tools work with a real group.


# Expanding Our Mosaic Game

During this stage of development, I expanded our mosaic prototype with new gameplay mechanics, local multiplayer support, and interface improvements. Our concept remains focused on players creating their own paths, pushing coloured blocks from supply pockets, and working together to complete a mosaic.

I added a second level based on the orange image. Once players complete the strawberry mosaic, the game progresses to the orange mosaic. This gives our prototype a clearer sense of progression and demonstrates how our concept can support different images and levels.

I also adjusted the bomb behaviour so explosion effects no longer freeze player movement. Players can keep moving while explosions happen. Being caught in a blast still sends a player back to spawn, while a block caught in the blast is destroyed and must be retrieved again.

To make navigation more interactive, I added randomly placed doors that players can open and close. These introduce another decision when moving through the map. In multiplayer, they also create opportunities for players to help each other or playfully interfere with someone else’s route.

Another addition was portable bombs. Players can discover these while clearing paths, collect them into an inventory, and place them during gameplay. The pickups remain hidden until the surrounding path is cleared. I added a two-second delay before collection so players have time to recognize what they found, without displaying a countdown.

I added teleporters that can transport players and blocks across the map. Some teleporters lead into enclosed trap rooms where players cannot dig their way out. They must use a teleporter to escape. This adds uncertainty to exploration and gives our existing traps another way to affect navigation.

For local multiplayer, I added the ability to press **P** to spawn a second player controlled with an Xbox controller. The second player uses the stick or D-pad to move, **A** to interact with doors, **B** to place bombs, and **X** to switch the map view. Both players share the same screen, giving us a working two-player setup as we continue developing our larger multiplayer concept.

I improved the tracking interface so the minimap and player list occupy a separate sidebar instead of covering players on the map. I cleaned up the text, removed duplicate minimap letters, and adjusted player tags so they don't cover avatars or extend outside the gameplay area. These changes make it easier to identify players and follow their positions.

I also added the supplied QR code beneath the player list so people can access the phone-controller link. After reviewing its size, I reduced the QR code and removed the “Phone controller” label. The sidebar now prioritizes the minimap first, the player list second, and the QR code third. The minimap stays fixed while the lower section can scroll, and clicking the smaller QR opens a larger version for scanning. I also corrected a layout issue that had caused the collapsed player-list button to disappear.

These additions helped me recognize how closely gameplay and interface design affect each other. Our prototype now offers more ways to explore, cooperate, and interfere with other players, but those interactions depend on clear information. Prioritizing the minimap and player list helps keep our shared-screen game readable as we add more features.

The latest interface changes passed compilation checks. Further playtesting is still needed to evaluate QR scanning, the new mechanics together, and how our layout performs with larger groups. The current multiplayer implementation supports two local players; larger online sessions and connecting phone-controller input remain future development work.

# Development Journal — Phone Controls and Arena Updates

**Date: November 24, 2026**

## Connecting Our Phone Controller

I connected the phone controller to our Unity prototype so players can join and control their own character from a phone while sharing the same game screen.

The phone controls now support:

- **Directional buttons:** move, clear paths, and push blocks.
- **A button:** open or close nearby doors.
- **B button:** place a portable bomb from the player’s inventory.

Each phone player receives a player ID that connects their character to the minimap and player list. The game generates a QR code for the current controller connection.

## Preparing Our Game for an Exhibition

The first connection relied on phones reaching the computer through the local network. Testing exposed connection problems, and requiring guests to change their phone settings would make joining our game inconvenient.

I changed the connection to use a public HTTPS link. This allows guests to join through venue Wi-Fi or mobile data. I successfully tested the controller on a phone and confirmed that it could control a player in our game.

I also added connection checks so the QR code appears only when the public link is ready, along with a retry option for connection problems.

The exhibition computer is now configured to keep running the game when its window loses focus and to keep the computer and display awake while the game is active. The standalone game also prevents accidental duplicate copies from opening.

The current public address is temporary, so we still need to arrange a permanent exhibition address.

## Adding Our Arena Background

I added the supplied background artwork beneath the playable arena. As players clear the diggable walls, they reveal the artwork underneath.

The image matches our arena’s proportions, so it fits without cropping or stretching. Our mosaic, colored pushable blocks, spawn room, trap rooms, and other gameplay objects remain visible above it.

## Adding Leaf Artwork to the Diggable Walls

I replaced the plain appearance of the diggable walls with the supplied leaf artwork. The larger image contains six tile variations, which repeat across the arena at the size of individual grid cells.

Players touch these leaf tiles to reveal a path. The colored blocks used to complete our mosaics keep their existing appearance.

I used sharp texture filtering to preserve the pixel artwork and kept the wall visibility updates small so clearing paths does not require replacing the entire arena image.

## Giving Our Map More Screen Space

I removed the upper and lower information banners and expanded the gameplay view to use the full screen height.

The right sidebar still contains our minimap, player list, and controller QR code. Player labels, bomb countdowns, and pickup notices continue to use the camera’s visible area to position themselves.

This gives our arena more room on screen and puts more attention on the players, paths, artwork, and mosaic.

## Testing and Next Steps

We successfully tested phone control on a real phone. The latest artwork and layout changes also passed code compilation checks for both supported input configurations.

Next, we'll review the updated visuals in Unity, test readability on the exhibition display, and rehearse with a larger group of phone players.

# Development Journal — Multiplayer Mosaic Prototype

Our mosaic prototype has developed into a shared multiplayer game designed for an exhibition. Players explore the same arena, uncover hidden objects, avoid hazards, and push coloured blocks into a central mosaic. These updates focused on making exploration more interesting, improving the shared-screen experience, and bringing our team’s artwork into the game.

We replaced the original labyrinth with removable terrain so players can create their own routes. Players push mosaic blocks instead of carrying them, which means they must clear enough space to get behind each block and guide it toward the centre. A block snaps into the mosaic when its colour matches the target. Players can cross other mosaic spaces to reach the correct position, making the puzzle easier to navigate as it fills up.

We also changed how players find the mosaic pieces. Each supply pocket starts with one coloured block, while the remaining pieces are hidden beneath removable terrain around the arena. Players now need to explore and uncover the pieces required to finish our mosaic. Completing the strawberry unlocks a second level featuring an orange-slice mosaic. We added the **2** key as a shortcut for testing level two.

Bombs and obstacles add risk to exploration. Buried mines become visible when players clear their surroundings, then start a countdown that gives nearby players time to escape or move a block to safety. Portable bombs are also hidden beneath the terrain. Once revealed, they have a short, unlabelled pickup delay so players can recognize what they found before collecting them. These bombs enter the player’s inventory and can be planted later.

Explosions send affected players back to spawn and destroy nearby mosaic blocks, requiring players to retrieve replacement pieces. We adjusted explosion handling so players can move freely during blasts. Buzz saws and lasers add hazards players must dodge while creating routes and pushing blocks.

We added doors that players can open or close, creating opportunities for cooperation and playful interference. Teleporters transport both players and blocks. Some lead into enclosed trap chambers where players cannot dig their way out and must use a teleporter to escape.

The supply pockets now have complete wood barriers, with no entrances. Players cannot remove this wood by walking into it or digging; they must find a bomb and blast an opening. We kept every wood image facing forward, including along the sides of the pockets. Pocket locations, the trap room, and teleporters now move to random positions when the game starts, resets, or changes level. The phone map follows these new layouts.

We improved the presentation for a larger shared-screen audience. Movement is smoother, player tags were adjusted to stay visible without covering characters, and the camera now tracks active players. We removed the upper and lower information banners and eventually the entire sidebar, giving the arena more screen space.

The game now begins with no players and shows a wide view of the map. Guests join using their phones, and the shared camera resumes following the active players. Phone controllers provide movement, an **A** button for doors, and a **B** button for planting bombs. Players can inspect the map on their phones and highlight their own character on the shared screen.

For the exhibition, we moved the QR code outside the game and prepared a printable version with a fixed joining address. The public HTTPS connection allows guests to join through venue Wi-Fi or mobile data. We also kept keyboard controls and the option to add a second Xbox-controlled player for local testing.

Our team’s artwork now gives the prototype a more consistent visual identity. Mushroom characters use different hat colours and player numbers to help people identify themselves. Sprout doors stand upright when closed and lower when opened. Acorns represent portable bombs, while pine cones represent buried mines.

We gave each level a distinct seasonal environment. Level one uses our autumn background and removable leaf tiles. Level two uses the snowy background and the new snow artwork for removable tiles. Clearing these tiles reveals the winter ground underneath. Resetting or undoing actions restores the appropriate artwork for the current level.

We checked the random arena layouts across 600 generated layouts and compiled the latest changes with both supported input configurations. Our next practical step is to test with a larger group to assess player visibility, phone connections, and how clearly the mechanics communicate during exhibition play.

# Final Development Journal — Paws & Pieces: The Foragers’ Grove

This final round of work brought **Paws & Pieces — The Foragers’ Grove** from a Unity prototype to a Windows game our team could share and run at the exhibition. We polished the opening sequence, refined the phone controller, and tested the steps a host and a first-time player would go through to start a session.

## Character art and arena polish

We made the mushroom characters larger and gave them walk animations so they would be easier to follow on a shared screen. We also added more animals and animated vegetable characters to the keyboard player’s preview rotation. Using **Spacebar**, our team could compare different designs in the arena while phone players kept their existing character art.

We gave the two levels distinct visual identities. The first level uses autumn leaves, sprout doors, and dirt teleporters. The second uses a snowy background, removable snow tiles, icicle doors, and snow-covered teleporters. A raised sprout or icicle shows that a door is closed. A low mound shows that it is open. These details help players read the arena while they are moving.

## Gameplay refinements

We fixed a problem where a mosaic block could get stuck against the arena border because the player could no longer get behind it to push it back. We also updated teleporters, including the trap teleporters, so that both players and mosaic blocks can travel through them. These changes mattered because our puzzle depends on pushing blocks through paths players make themselves. A block that gets stuck permanently can prevent everyone from finishing the mosaic.

## Phone controllers and exhibition setup

We kept the directional pad visible as a reference and placed a transparent thumbstick over it. We also adjusted how movement inputs are sent so the phone controller responds more consistently when a player changes direction or releases the stick. Each phone can highlight its own character, which helps players find themselves on the shared screen. We also cleaned up the disconnect flow so the controller closes when a player taps **X**.

Our team moved the QR code off the game screen and onto a printable sign beside the display. That gave the arena more screen space and gave guests one place to look when they wanted to join. The same printed code can be reused after the game restarts because it points to a fixed page that directs guests to the current session.

During Windows testing, we found that the game could start its local controller server even when Cloudflare failed to give it a public address. We added an automatic retry and a **Retry QR connection** button on the title screen. We then verified that the existing printed QR opened the phone controller from the updated Windows build. The title screen shows **Ready to scan** once the public link is ready.

## Title screen and Windows release

The game now opens with a **Made with Unity** splash, followed by our illustrated title card. The title stays on screen for a few seconds; then the characters animate together as they build the strawberry mosaic. The sequence returns to the title card and loops until the host presses **Enter**. At that point, the arena opens with no players spawned, and guests can join from their phones.

We credited **TEAM BEACH** and our team members **Bianca Gauthier, Emma Beldick, Alexandre Casanova-Frascarella, Cheuk Ling Wong, and Hubert Sia** on the title screen.

We packaged the Windows `.exe` and its supporting files in one ZIP so the game can run without installing the Unity Editor. The build opens fullscreen at the monitor’s native resolution. We verified the fullscreen layout and tested both ways to quit in-game. The host can click **Quit** on the title screen or press **Esc** in the arena and confirm.

## Handover and reflection

We added code comments and consolidated the phone-controller explanation in the developer guide so future student developers can trace the connection from the printed QR to Unity. The Windows package also includes a launch guide and printable QR files for the next host.

Testing the standalone build showed us how many details shape the experience before anyone moves a character. The title screen tells the host when to start and tells guests when they can scan. The fullscreen arena gives everyone a clear view of the shared puzzle. The quit controls give the host a clear way to end the session. Those final touches made our game easier to present, play, and hand over.




## What worked at the exhibition

Many players at the exhibition found our game fun and thought the characters were adorable. It was rewarding to see players work together to complete the mosaic. I also noticed some friendly competition between players. I liked seeing both dynamics in the same game. Everyone had a shared goal, and players still found room to compete with each other along the way.

## What I would improve in the future

I would add a **left-handed layout** to our phone controller. Players could switch the thumbstick to the right side and the action buttons to the left, depending on which hand they prefer to use for movement.

I would also make **digging a separate action**. Right now, players clear dirt by moving into it. Having to press a button to dig through the next tile would make clearing dirt less automatic and give players more reason to think about where they want to open a path.

For the visuals, I would work with our team to **settle on one art style and finish the remaining artwork**. We explored different looks for our characters and environments throughout development. Choosing a direction together would help us finish the characters, tiles, and interface so they feel like they belong in the same game.

## My final thoughts on the project

I’m proud of how our original maze prototype became a collaborative game. Early on, I was focused on whether a player could move through the arena and push a block into the right spot. By the end, our team was thinking about how someone joins, finds their character on the shared screen, and sees their contribution to the mosaic.

My biggest takeaway was how much we learned by watching people play. We designed the mosaic as a shared goal, and the exhibition showed us that players could make the experience their own through cooperation and competition. Seeing people enjoy our characters and work together to finish the picture was a satisfying way to end the project.
