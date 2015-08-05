## Game Design
**StiKs and Stones**

### Objective
> Don't let the StiK fall for as long as you can by tapping. The game should be fun for short cycles but also hard and frustrating. 

### Gameplay Mechanics

>The game uses simple physics. The game is single player. The StiK can tilt left or right until it falls off the hand holding it. The StiK should not be able to be balanced infinitely. The game contains a StiK, Stones and a ground. Stones will knock your StiK down if not careful. Score will be tracked by how long the Stick is balanced before it falls. One maybe able to get more points by obtaining coins or the coins could be used in an in-game score. Later one may be able to share their score. 
**Core Loop:**

	Start Game -> balance Stick -> Stick falls -> play again

### Level Design

>Only one Game Play Scene. There will be a StiK balancing on tip on the hand. The scene will be vertical because everything is tall and not wide. 

## Technical
### Scenes
* Game Play

### Controls/Input
* tapping based controls
 * Tap Left side to add right tilt to Stick 
 * Tap Right side to add left tilt to Stick

### Classes/CCBs
* Scenes
 * Game Play
* Nodes/Sprites
 * StiK
 * Stones
 * Animations
  * Initial Launch
  * Engraving High Score on Stick

## MVP Milestones
### Week 1 (7/13 - 7/17/2015)
* Implement a Stick that is affected by physics
 * A Hand that the Stick balances on
 * Stick should automatically start to lean/fall because it’s impossible to balance a Stick forever
 * Stick tilt should accelerate as it falls more
 * Implement tapping that tilts Stick left or right
 * Restart button/ Restarts automatically and there is an animation that shows it’s starting again when one taps
 * Implement the scoring system
 * Implement Stone projectiles
	
### Week 2 (7/19 - 7/24/2015) - finishing core gameplay
* Play Test and Save User Data
* add Tap to start
* Polish
 * Get sprites (stones, pencil, background, font)
 * Make Animations (Blowing Animation)
* Refine Game
* Introduce New Mechanics Slowly For noobs. So make Stones start falling later

### Week 3 (7/27 - 7/31/2015)
* Now can't perfectly balance StiK
* Add Game Over/ Ending Screen
 * Tells last score
* High Score
* Refine
 * Difficulty Scaling
 * Sprites and Animations
  * Shimmering Ocean
  * Clouds
* Always Spawn 3 at a time

### Week 4 (8/3 - 8/7/2015) - finishing the polish
* Refine Sprites and Animations
 * Wind blowing grass animation
 * stone hitting ground animation (blades of grass flies up)
 * High Score Animation (or going to put high score into end game scene)
* More Rewarding Experience
 * Different types of StiKs
 * Differentbackgrounds
  * either obtain wen getting certain amount points/coins
  * or obtain during gameplay and it changes automatically so they can say to their friends, "I got to the dojo level!" or "I made it to the desert!"
* Refine Game
 * More Mechanics
  * coins
  * Stones
   * Not all Stones Show up Bug
   * Warnings
   * Density scaling
* Sharing Score / Game Center
* Add loading screen
* Add Game Icon
* Sounds (free sound.org)
* Attributions

### Week 5 (8/10 - 8/14/2015) - Game Launch
* Refine
* Ship
* Analyze Reviews and Feedback
* Refine based on feedback