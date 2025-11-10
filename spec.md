# Game Design Document: "Escape from Birmingham Jail"

## Overview

**Title:** Escape from Birmingham Jail  
**Genre:** Side-scrolling platformer with stealth elements  
**Platform:** Web-based (browser)  
**Target Playtime:** 30-60 minutes full game, 5 minutes per level  
**Tone:** Biting political satire of current US politics  

### Core Concept
A modern side-scroller inspired by classics like Ninja Gaiden, Prince of Persia, Pitfall, and Commander Keen. Players control Genius Gary as he escapes from Alabama's oppressive environment, traveling westward to the enlightened California. The journey follows real US interstate routes (I-22 to I-40) with state-specific obstacles and political satire.

### Protagonist
**Name:** Genius Gary  
**Motivation:** Escaping oppressive Alabama for erudite California  
**Movement:** Run, jump, special moves  
**Upgrade:** Can discover/unlock a onewheel for improved speed  

---

## Technical Specifications

### Development Stack
- **Engine:** Phaser 3 (excellent pixel art support, solid physics)
- **Level Editor:** Tiled (for visual level design)
- **Art Creation:** Aseprite or similar pixel art tools
- **Language:** JavaScript/HTML5
- **Target:** Modern web browsers (desktop and mobile)

### Resolution Strategy
- **Internal Game Resolution:** 960x540 or 1280x720 (16:9 aspect ratio)
- **Tile Size:** 32x32 or 64x64 pixels
- **Scaling:** Clean scaling to 1920x1080 and 4K displays
- **Viewport Handling:** 
  - Responsive canvas that scales to browser window
  - Maintain aspect ratio with letterboxing as needed
  - Touch control overlay for mobile devices

### Art Style
- **Visual Style:** Pixel art
- **Asset Strategy:** Modified asset packs for rapid prototyping
  - Kenney's Pixel Platformer (base character and environment)
  - Prison/modern building tilesets from itch.io
  - Modern city packs for urban sections
- **Modifications Needed:**
  - Recolor guard sprites to sheriff/police colors
  - Add security camera sprites
  - Create state-specific signage

---

## Game Mechanics

### Core Abilities
1. **Tech Moves** - Hacking electronic obstacles, using gadgets
2. **Physical Moves with a Twist** - Calculated trajectory jumps, momentum-based physics tricks
3. **Inventory System** - Collect and strategically use items

### Health & Lives System
- **Starting Lives:** 3
- **Extra Lives:** 1-ups findable throughout levels
- **Power-ups:** Damage shields for protection
- **Death Result:** Return to last checkpoint

### Stealth Mechanics (Tutorial/Opening)
- **Movement Speeds:** Walk (quiet) vs Run (noisy)
- **Crouching/Hiding:** Behind objects to avoid detection
- **Vision Cones:** Guards have simple rectangular detection zones
- **Detection Result:** Instant reset to last checkpoint
- **Checkpoint System:** Automatic saves at room exits

---

## Route & Level Structure

### Journey Path
**Starting Point:** Birmingham, Alabama  
**Route:** I-22 to Memphis, then I-40 westward  
**Destination:** California  

### States/Levels (In Order)
1. **Alabama** - Birmingham to state line
2. **Mississippi** - Brief crossing on I-22
3. **Tennessee** - To Memphis
4. **Arkansas** 
5. **Oklahoma**
6. **Texas** - Through Amarillo
7. **New Mexico** - Through Albuquerque
8. **Arizona** - Through Flagstaff
9. **California** - Final destination

### Hub Cities
Major cities along the route serve as hub areas for:
- Spending collected resources
- Upgrading abilities
- Story exposition
- Saving progress

**Hub Locations:**
- Memphis, TN
- Oklahoma City, OK (implied)
- Amarillo, TX
- Albuquerque, NM
- Flagstaff, AZ

### Level Transitions
- Map screen showing USA with Gary's progress
- Path highlighted along the interstate route
- Current location marker

---

## Political Satire Elements

### Obstacle Themes by State

#### Alabama/Mississippi
- Falling Confederate monuments
- "Banned book" barriers
- Legislative culture war distractions
- Industrial/jail obstacles

#### Tennessee
- Healthcare gaps to jump over
- Country music venues with ideological purity tests

#### Arkansas
- Gerrymandered maze sections

#### Oklahoma
- Fracking sinkholes
- Tornado deniers

#### Texas
- Power grid failures
- Extreme weather (denied by officials)
- Border wall construction zones
- Oil derricks
- Tumbleweeds, longhorn cattle

#### New Mexico/Arizona
- Water shortage puzzles
- Election "audit" obstacles

#### California
- Rising housing cost platforms
- Tech bro enemies
- Wildfire zones

### Boss Battle Design

#### Core Concept
- **Multi-phase battles** that expose hypocrisy through gameplay mechanics
- **Hypocrisy revealed through mechanics** rather than explicit text
- **Political figures** parodied as end-level bosses

#### Boss Attack Patterns (Examples)
- **Deflection Attacks** - Redirecting blame that Gary must dodge
- **Gaslighting Fog** - Obscures screen until truth beacon is found
- **Corruption Spawn** - Summons lobbyists and sycophant enemies
- **Policy Flip-Flop** - Changes attack patterns mid-battle
- **Gerrymandering** - Reshapes battlefield for advantage
- **Filibuster** - Endless talking that slows Gary down

#### Hypocrisy Mechanics
- **Pattern-based:** Boss's own attacks contradict their stated positions
- **Resource-based:** Boss draws power from sources they publicly oppose
- **Mirror mechanics:** Boss's attacks can be turned against them using their own logic
- Examples:
  - "Law and order" boss breaks their own rules
  - "Freedom" boss restricts Gary's movement options
  - "Small government" boss creates expanding control zones
  - "Free speech" boss creates censorship attacks

---

## First Stage Prototype: Alabama

### Level 1: "Escape from Birmingham Jail"

#### Structure (5 minutes total)
1. **Jail Break (Stealth Tutorial)** - 3-4 screens
2. **Birmingham Escape (Platforming)** - 8-10 screens

#### Stealth Tutorial Sequence
1. **Movement Basics** 
   - Sneak past sleeping guard
   - Teach walk vs run speeds

2. **Crouching/Hiding**
   - Duck behind desks
   - Hide behind file cabinets labeled "missing files"

3. **Timing Patterns**
   - Security cameras that pan predictably
   - Cameras labeled "For Your Safety"

4. **Tech Ability Introduction**
   - Hack keypad to open door
   - Simple button sequence puzzle

5. **Inventory Introduction**
   - Find keycard
   - Use on evidence room door

6. **Environmental Satire**
   - Navigate "civil asset forfeiture" room
   - Guards counting seized money

#### After Jail Break
- Transition to action platforming
- Downtown section: Abandoned industrial areas
- Suburbs: HOA enforcers, identical house maze
- Rural stretch: Cotton field obstacles (handled sensitively)
- Boss area: State capitol steps

---

## Code Architecture

### Initial File Structure
```
/src
  /scenes
    - GameScene.js       // Main Alabama level
    - HubScene.js        // Memphis hub (future)
    - MapScene.js        // USA progress map
  /sprites
    - Player.js          // Gary's movement, states
    - Guard.js           // Patrol AI with vision cones
    - Boss.js            // Base boss class
  /managers
    - CheckpointManager.js  // Handle instant resets
    - InventoryManager.js   // Item system
    - DialogueManager.js    // Story/satire delivery
  /data
    - levelData.js       // Level layouts
    - enemyPatterns.js   // Guard patrol routes
```

### Player States
- IDLE
- WALKING
- RUNNING
- SNEAKING
- CROUCHING
- JUMPING
- ONEWHEEL (when unlocked)

### Guard AI States
- PATROL
- ALERT
- SEARCHING
- RETURNING

---

## Collectibles & Items

### Potential Collectibles
- **Facts/Truth** - Dispel misinformation clouds
- **Voter Registration Forms** - Bonus items for score
- **Constitutional Amendments** - Power-ups
- **Evidence** - Use against bosses
- **Keycards** - Access restricted areas
- **Tech Upgrades** - Enhance Gary's abilities

---

## UI/UX Considerations

### HUD Elements
- Lives counter
- Current shield status
- Inventory slots (limited)
- Score/Progress meter
- Current state indicator

### Mobile Controls
- Virtual D-pad (left side)
- Action buttons (right side)
  - Jump
  - Interact/Hack
  - Inventory
- Context-sensitive prompts

---

## Audio Requirements (Future)

### Music
- Chiptune/8-bit style
- State-specific musical themes
- Tension music for stealth sections
- Boss battle themes

### Sound Effects
- Movement sounds (footsteps vary by speed)
- Detection alerts
- Item collection
- Tech/hacking sounds
- Environmental hazards

---

## Development Priorities

### Phase 1: Core Prototype ✓ Current Focus
1. Basic Phaser 3 setup
2. Gary movement mechanics
3. Stealth tutorial implementation
4. Guard AI with vision cones
5. Checkpoint system
6. Basic tilemap for jail level

### Phase 2: Full Alabama Level
1. Complete level design
2. Environmental obstacles
3. First boss implementation
4. Basic inventory system
5. Transition to map screen

### Phase 3: Polish & Expansion
1. Hub city (Memphis)
2. Second state (Mississippi or Texas)
3. Onewheel mechanics
4. Save system
5. Additional boss patterns

### Phase 4: Full Game
1. All 9 states
2. All hub cities
3. Complete narrative
4. Achievements/scoring
5. Mobile optimization

---

## Narrative Notes

### Opening
Gary, a tech-savvy intellectual, finds himself in Birmingham City Jail after [satirical reason - perhaps arrested for possessing banned books, teaching critical thinking, or other politically charged reason]. The game opens with his escape.

### Journey Motivation
Each state presents obstacles that reinforce why Gary needs to reach California - a promised land of tech innovation, intellectual freedom, and progressive values (though California will have its own satirical obstacles when he arrives).

### Ending Considerations
- Does Gary find California is not the utopia he expected?
- Perhaps a sequel: "Escape from Silicon Valley"?

---

## Risk Considerations

### Content Sensitivity
- Political satire should punch up, not down
- Avoid content that could be genuinely harmful
- Historical references (especially in Deep South) need careful handling
- Consider content warnings for political themes

### Technical Risks
- Browser performance with particle effects
- Mobile touch control responsiveness
- Save system complexity for web platform
- Asset loading times

### Scope Management
- Start with ONE complete state
- Prototype boss battle mechanics early
- Keep levels to 5-minute target
- Consider early access/episodic release

---

## Success Metrics

### Gameplay
- Tutorial completion rate > 90%
- Average time per level: 4-6 minutes
- Boss battles: 2-3 attempts average
- Mobile playability confirmed

### Engagement
- Players understand satire through mechanics
- Social media sharing of boss battles
- Completion rate for available content
- Player feedback on political humor

---

## Next Steps

1. **Set up development environment**
   - Initialize Phaser 3 project
   - Configure build pipeline
   - Set up version control

2. **Acquire/modify asset packs**
   - Download base sprite sets
   - Create custom modifications
   - Design tile palette

3. **Implement core mechanics**
   - Gary's movement system
   - Basic collision detection
   - Checkpoint system

4. **Build stealth tutorial**
   - Guard patrol patterns
   - Vision cone detection
   - Reset mechanics

5. **Playtest and iterate**
   - Confirm 5-minute timing
   - Test difficulty curve
   - Validate satire lands properly

---

*Document Version: 1.0*  
*Date: November 2024*  
*Status: In Active Development*
