# Xianheng Hotel Game Design Document

## 1. Project Overview

**Title:** Xianheng Hotel: A Kong Yiji Experience  
**Genre:** Interactive Fiction / Story-Driven Adventure  
**Setting:** Late Qing Dynasty China - A traditional wine shop/hotel serving scholars and common folk  
**Core Theme:** Social commentary on scholarly pretension, class struggle, and human dignity

---

## 2. Story & Setting

### 2.1 Historical Context
The game is set in the Xianheng Hotel, a modest establishment in late Qing Dynasty China that serves as a microcosm of society. The hotel represents a neutral space where scholars, merchants, workers, and beggars interact, revealing the complexities of class, education, and human worth.

### 2.2 Primary Locations

#### The Xianheng Hotel Main Hall
- **Description:** A modest wine shop with wooden tables, stools, and a counter. Warm lamplight illuminates the space during evening hours. Walls display faded decorations and occasional scholarly writings.
- **Atmosphere:** Casual, welcoming yet somewhat worn; carries the weight of countless stories
- **Interactive Elements:** Tables for serving customers, counter for transactions, doors leading to kitchen and back rooms

#### The Counter
- **Function:** Main trading hub where transactions occur
- **NPCs:** Proprietor and counter staff
- **Interactions:** Ordering food/drink, purchasing goods, receiving payment

#### The Kitchen
- **Description:** Where food and drink are prepared
- **Function:** Resource generation point
- **Details:** Simple cooking equipment, storage for supplies

#### Street Outside
- **Description:** Represents the broader social world
- **NPCs:** Passersby, beggars, street vendors
- **Interactions:** News gathering, casual encounters

---

## 3. Character System

### 3.1 Main Characters

#### Kong Yiji
- **Role:** Central character/tragic protagonist
- **Background:** Fallen scholar who wears a tattered long gown despite poverty; haunted by failed imperial examinations
- **Personality Traits:**
  - Pretentious about his scholarly education
  - Self-delusional regarding his social status
  - Sensitive to perceived disrespect
  - Capable of dry wit and dark humor
  - Genuinely caring beneath the facade
- **Speech Pattern:** Uses classical Chinese references, corrects others' language, makes literary allusions
- **Character Arc:** From isolated figure to sympathetic character (through player understanding)
- **Key Dialogues:**
  - Insists on "humiliating" instead of "stealing" when discussing past misdeeds
  - Corrects pronunciation and grammar of others
  - Makes references to classical texts
  - Expresses bitterness about scholarly recognition

#### The Proprietor
- **Role:** Hotel owner/manager
- **Background:** Practical businessman running an establishment
- **Personality:**
  - Pragmatic and observant
  - Sympathetic but businesslike
  - Protective of those he trusts
  - Quick-witted and knowledgeable about customers
- **Relationship to Kong Yiji:** Allows credit, shows quiet compassion while maintaining boundaries
- **Dialogue Pattern:** Direct, colloquial, occasionally humorous at others' expense

#### Regular Customers
- **Young Apprentices/Workers:**
  - Entry-level characters in the social hierarchy
  - Often mock Kong Yiji out of ignorance or cruelty
  - Represent the working class
  - Dialogue: Simple, straightforward, sometimes crude

- **Merchants & Traders:**
  - Middle-class customers seeking profit
  - Pragmatic outlook on life
  - Sometimes engage with Kong Yiji in business

- **Other Scholars:**
  - Educated men of various degrees of success
  - May sympathize with Kong Yiji or distance themselves
  - Engage in literary discussions

- **Beggars & Poor Folk:**
  - Represent the lowest social tier
  - May interact with Kong Yiji with kinship
  - Tell stories of hardship

#### The Boy (Optional character)
- **Role:** Witness to Kong Yiji's life
- **Perspective:** Innocent observer transitioning to understanding
- **Arc:** From judgment to sympathy

---

## 4. Economic System

### 4.1 Currency & Pricing (Based on Novel References)

#### Price List (in copper coins - 文)
- **Food & Drink:**
  - Simple wine (small cup): 2 coins
  - Better quality wine: 5 coins
  - Mixed wine with vegetables: 8 coins
  - Anise bean snack: 4 coins
  - Simple meal: 10 coins
  - Decent meal: 20 coins

- **Services:**
  - Room rental (per night): 30-50 coins
  - Messenger service: 5-15 coins
  - Information brokerage: Variable

- **Goods:**
  - Cheap clothing repair: 5 coins
  - Writing materials (brush/ink): 8-15 coins
  - Books: 50-200 coins

#### Economic Mechanics
- **Player Wallet System:** Track money earned and spent
- **Debt Tracking:** Remember who owes whom (Kong Yiji's debt to proprietor)
- **Bartering System:** Option to trade goods/services instead of coins
- **Credit System:** Certain NPCs offer credit based on reputation
- **Wage System:** Earning money through work or services

### 4.2 Economic Scenarios
- Managing limited funds while operating the hotel
- Kong Yiji's recurring debt and payment cycles
- Customer ability to pay vs. willingness to pay
- Resource scarcity affecting dialogue options

---

## 5. Dialogue & Speech System

### 5.1 Dialogue Categories

#### Formal/Literary Speech (Kong Yiji & Educated Characters)
- Classical Chinese references and allusions
- Proper grammatical structures
- Four-character phrases (chengyu)
- Examples:
  - "This is truly a matter of great consequence"
  - "As the ancients say..."
  - "Your erudition is notable"

#### Common/Colloquial Speech (Working Class)
- Direct, practical communication
- Occasional crude language
- Humor based on everyday situations
- Examples:
  - "What'll you have?"
  - "That scholar's at it again"

#### Dialectical Speech
- Regional variations in pronunciation
- Kong Yiji corrects others' "improper" pronunciation
- Creates comedy through miscommunication

### 5.2 Dialogue Mechanics
- **Choice-Based System:** Multiple response options reflecting different attitudes
- **Consequence Tracking:** Remember how you treated characters
- **Reputation System:** Word spreads about player actions
- **Correction Mechanic:** Kong Yiji and other scholars correct speech/facts
- **Callback System:** Reference previous conversations

### 5.3 Key Dialogue Scenarios

#### The "Humiliating" vs. "Stealing" Moment
- Dialogue emphasizing linguistic precision
- Shows Kong Yiji's character: educated but delusional
- Player can respond with sympathy, mockery, or neutrality

#### Social Status Discussions
- Conversations about scholarly vs. common worth
- Kong Yiji defending his scholar identity
- Other characters' perspectives on class

#### Debt Conversations
- Negotiations about payment
- Explanations for inability to pay
- Proprietor's tolerance and limits

---

## 6. Interaction Mechanics

### 6.1 Core Interactions

#### Serving Customers
- **Selection System:** Choose what to serve (based on availability)
- **Quality System:** Better service increases tips and reputation
- **Timing System:** Fast service appreciated by some, slow service by others
- **Conversation:** Engage with customers while serving

#### Managing Finances
- **Tracking Income:** Record earnings from services and sales
- **Expense Management:** Track costs of supplies
- **Budgeting:** Allocate resources for operations
- **Profit Calculation:** Simple accounting system

#### Character Relationship Building
- **Greeting System:** Regular interactions with recurring NPCs
- **Memory System:** Track shared history with characters
- **Favor System:** Build up goodwill through helpful actions
- **Reputation Tracking:** How NPCs perceive the player

#### Information Gathering
- **Rumor System:** Overhear and learn about the community
- **Quest Triggers:** Conversations lead to optional tasks
- **Social Commentary:** Learn about wider world events through dialogue

### 6.2 Action Systems

#### Action Categories
1. **Serve:** Provide food/drink to customers
2. **Talk:** Initiate conversation
3. **Listen:** Eavesdrop on nearby conversations
4. **Help:** Offer assistance to customers or staff
5. **Ask:** Question characters about specific topics
6. **Observe:** Look closely at details
7. **Move:** Navigate between locations
8. **Wait:** Pass time (affects game state)

#### Consequence System
- **Immediate:** Direct responses from NPCs
- **Short-term:** Changes in customer behavior within same session
- **Long-term:** Reputation effects over multiple days
- **Branching:** Different dialogue/events based on choices

### 6.3 Special Interactions

#### Kong Yiji Encounters
- **Initial Wariness:** He may be guarded with new people
- **Shared Meals:** Breaking bread creates bonding opportunities
- **Literary Discussion:** Engage him in scholarly debate
- **Assistance:** Offering help despite his pride
- **Misunderstandings:** Opportunities to accept or correct him

#### Daily Routines
- Regular customers arrive at predictable times
- Kong Yiji appears in patterns (mornings before work, evenings)
- Kitchen staff work scheduled hours
- Closing procedures at day's end

#### Reactive Events
- Customers arriving excited with news
- Conflicts between characters
- Unexpected arrivals (officials, beggars, traveling merchants)
- Weather changes affecting patronage

---

## 7. Gameplay Mechanics

### 7.1 Time System
- **Day/Night Cycle:** Game progresses through multiple days
- **Time Progression:** Actions consume time
- **Schedule Tracking:** Know when key NPCs appear
- **Seasonal Changes:** Subtle shifts in atmosphere and available items

### 7.2 Resource Management
- **Inventory System:** Track items, food, money
- **Supply Purchasing:** Buy ingredients from suppliers
- **Storage Management:** Limited space for goods
- **Expiration System:** Some items spoil over time

### 7.3 Mood/Reputation System
- **NPC Moods:** Characters have emotional states affecting dialogue
- **Reputation Tracks:** Individual reputation with each NPC
- **Community Reputation:** Overall standing in the community
- **Consequences of Reputation:** Better/worse treatment based on standing

### 7.4 Learning System
- **Skill Development:** Improve serving, talking, understanding
- **Knowledge Accumulation:** Learn lore about characters and setting
- **Dialogue Unlock:** New options available as you understand characters better
- **Achievement Tracking:** Remember significant moments

---

## 8. Narrative Elements

### 8.1 Major Themes

#### Social Stratification
- Visible class distinctions between scholar, merchant, and worker
- Question of dignity across classes
- Examination system as social mobility (or barrier)

#### Dignity and Worth
- What gives a person value?
- Is education or work more honorable?
- Human suffering and compassion

#### Delusional Hope
- Kong Yiji's clinging to scholarly identity despite poverty
- How people rationalize their circumstances
- Coping mechanisms for failure

#### Community
- The hotel as a social hub where all classes meet
- How a community treats its most vulnerable members
- Bonds formed through shared space

### 8.2 Story Arcs

#### Kong Yiji's Arc
- **Act 1:** Mysterious stranger; source of humor/mockery
- **Act 2:** Revealed depths; tragic aspects emerge
- **Act 3:** Crisis and realization (player impact on outcome)
- **Resolution:** Various endings based on player choices

#### Player Character Arc
- **Arrival:** New to the hotel
- **Settling In:** Learning the routine and community
- **Involvement:** Deeper understanding of characters' struggles
- **Reflection:** Reckoning with what you've witnessed

#### Community Arc
- **Static Elements:** The hotel and its operations
- **Dynamic Elements:** How events change relationships
- **Long-term Impact:** Player decisions affect future interactions

### 8.3 Multiple Endings

#### Ending Variations Depend On:
- How Kong Yiji was treated
- Whether assistance was offered
- How much was learned about his character
- Player's overall ethical choices
- Relationships built with other characters

#### Possible Ending Tones:
- **Bittersweet:** Compassionate but realistic
- **Hopeful:** Unexpected redemption
- **Tragic:** Consequence of neglect
- **Ambiguous:** Leaving interpretation open

---

## 9. Game Systems Overview

### 9.1 Save/Load System
- Save at specific decision points
- Multiple save slots for different approaches
- Auto-save after major events

### 9.2 UI/UX Elements
- **Menu System:** Simple, period-appropriate interface
- **Dialogue Box:** Clear presentation of options
- **Inventory Display:** Visual representation of items
- **Status Indicators:** Money, reputation, time of day
- **Journal:** Track conversations and learn lore

### 9.3 Audio/Visual Direction
- **Aesthetic:** Warm, nostalgic visual style
- **Color Palette:** Earthy tones with warm lamplight
- **Sound Design:** Ambient restaurant sounds, period-appropriate
- **Music:** Traditional Chinese instruments, melancholic yet hopeful

---

## 10. Development Considerations

### 10.1 Player Agency
- Meaningful choices that affect story outcomes
- Multiple paths to similar goals
- Optional content respecting player agency
- No "wrong" choices, just different perspectives

### 10.2 Accessibility
- Clear dialogue options
- Ability to review past conversations
- Adjustable reading speed
- Optional background context for unfamiliar references

### 10.3 Replayability
- Multiple endings encourage replay
- Different playstyles (empathetic vs. cynical)
- Hidden dialogue options based on knowledge
- Easter eggs and secrets

### 10.4 Educational Value
- Learn about Qing Dynasty social structure
- Understand classical Chinese references
- Explore literary themes of the source material
- Cultural context naturally integrated

---

## 11. Implementation Roadmap

### Phase 1: Core Systems
- [ ] Time/day cycle system
- [ ] Basic dialogue system
- [ ] Character state tracking
- [ ] Money/economy system
- [ ] Navigation between locations

### Phase 2: Character Development
- [ ] Kong Yiji character AI and dialogue
- [ ] Proprietor interactions
- [ ] Regular customer routines
- [ ] NPC reputation system

### Phase 3: Interaction Layers
- [ ] Serving mechanics
- [ ] Quest system
- [ ] Information gathering
- [ ] Relationship branching

### Phase 4: Polish & Content
- [ ] Multiple endings implementation
- [ ] Optional content expansion
- [ ] Dialogue refinement
- [ ] UI/UX implementation

### Phase 5: Testing & Balancing
- [ ] Playtesting and feedback
- [ ] Economy balance
- [ ] Dialogue testing
- [ ] Ending variation verification

---

## 12. Asset List

### Text Assets Needed
- [ ] 500+ unique dialogue lines
- [ ] Environmental descriptions
- [ ] Background lore documents
- [ ] NPC biography files
- [ ] Achievement/trophy descriptions

### System Assets Needed
- [ ] Character state machine definitions
- [ ] Dialogue tree structure
- [ ] Reputation calculation system
- [ ] Economy balancing formulas
- [ ] Event trigger conditions

### Design References
- Character relationship maps
- Timeline of events
- Location layout diagrams
- Economic system spreadsheets
- Dialogue decision trees

---

## 13. Target Experience

The player should feel:
- **Immersed** in the late Qing Dynasty setting
- **Empathetic** toward Kong Yiji's struggles
- **Responsible** for their treatment of characters
- **Thoughtful** about themes of dignity and class
- **Invested** in the community and its people

The game succeeds when players understand that Kong Yiji is not merely an object of ridicule, but a human being whose worth extends beyond social status or conventional success.

---

## 14. Creative Vision

**"Xianheng Hotel: A Kong Yiji Experience"** aims to translate the psychological depth and social commentary of its source material into interactive form. By placing the player as an active participant in this community, we create opportunities for genuine moral reflection and emotional connection.

The game challenges the player to see beyond surface judgments, to understand the humanity in those society has discarded, and to recognize that dignity is not measured by scholarly success or social position, but by how we treat one another in our shared spaces.

---

**Document Version:** 1.0  
**Last Updated:** 2026-01-11  
**Status:** Ready for Development  
**Primary Developer:** ZENGJUN2004
