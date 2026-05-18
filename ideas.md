# Imposter Game Night

# Vision

A cinematic one-phone social deduction party game designed for large game nights.

The phone acts like an intelligent game host:
- assigning roles
- controlling pacing
- announcing players
- guiding game phases
- creating suspense
- handling timers and voting

The experience should feel:
- suspenseful
- social
- chaotic
- cinematic
- fast-paced
- easy to understand

The goal is to create:
- tension
- laughter
- accusations
- panic
- memorable social moments

The app should feel less like:
"a mobile app"

and more like:
"an interactive game host."

---

## Core Experience

Players sit together using ONE shared phone.

The phone is passed around the group.

Most players receive the same secret word.

Imposters must:
- blend in
- survive voting
- figure out the hidden word

The game controls:
- reveals
- speaking order
- pacing
- voting
- suspense

through animations, sound, timers, and AI narration.

---

## Main Design Goals

- Fast pacing
- Minimal confusion
- High tension
- Smooth transitions
- Strong atmosphere
- Mobile-first experience
- Designed for 17–20 players
- Easy to start playing immediately

---

## Core Philosophy

The experience matters more than complexity.

Priority order:
1. Smooth pacing
2. Clear instructions
3. Social interaction
4. Suspense
5. Visual polish

# Systems

## Core Gameplay System

The game is built around a phase-based system.

Main game flow:

SETUP
↓
ROLE ASSIGNMENT
↓
PHONE PASSING
↓
DISCUSSION
↓
RANDOM PLAYER TURNS
↓
OPEN DISCUSSION
↓
VOTING
↓
RESULTS
↓
NEXT ROUND

The game should always clearly show:
- current phase
- whose turn it is
- what happens next

---

# Player System

## Player Setup

Players can:
- add names
- remove names
- randomize seating order
- choose game mode
- choose categories

Recommended player count:
- 4–20 players

Optimal experience:
- 8–16 players

---

# Role System

## Main Roles

### Civilian
Receives the main secret word.

Goal:
- identify the imposter
- survive the round

---

### Imposter
Must survive without revealing themselves.

Easy mode:
- receives no word

Hard mode:
- receives a similar but incorrect word

Example:
Players: "Pizza"
Imposter: "Burger"

Goal:
- blend in
- infer the real word
- avoid being voted out

---

# Difficulty Modes

## Easy Mode

Features:
- 1 imposter
- longer timers
- simple categories
- normal speaking order
- beginner-friendly pacing

---

## Hard Mode

Features:
- multiple imposters
- similar words
- shorter timers
- random speaking order
- advanced categories
- hidden twists

---

# Turn System

## Randomized Speaking Order

The system dynamically selects players.

Example:
7 → 2 → 11 → 5

Benefits:
- prevents predictable patterns
- increases tension
- keeps everyone alert
- makes bluffing harder

The order should change every round.

---

# Pass-The-Phone System

The game is designed around ONE shared device.

Flow:
1. Current player finishes
2. Screen locks
3. Phone vibrates
4. "Pass the phone..." appears
5. Next player taps and holds
6. Secret information appears

This prevents accidental reveals.

---

# AI Narrator System

The app acts as a digital game host.

Responsibilities:
- announcing turns
- controlling pacing
- explaining phases
- warning about timers
- revealing results

Example lines:
- "Discussion begins..."
- "Player 5..."
- "Voting phase activated..."
- "The imposter survives..."

---

# Voting System

## Voting Phase

After discussion:
- players vote secretly
- one player at a time
- using the shared phone

The system:
- tracks votes
- handles ties
- reveals results dramatically

---

# Timer System

Different timers exist for:
- role reveals
- speaking turns
- open discussion
- voting

The timer system should:
- create pressure
- maintain pacing
- avoid dead time

---

# Audio System

## Features

- narrator voice
- suspense sounds
- countdown sounds
- vibration feedback
- dramatic reveals

Audio should improve:
- immersion
- pacing
- tension

without becoming annoying.

---

# Category System

## Default Categories

- Food
- Movies
- Countries
- Sports
- Animals
- Jobs
- Famous People

---

## Custom Categories (Future)

Players can create:
- inside jokes
- friend-group references
- custom word packs

---

# Chaos Features (Future)

Potential future systems:
- double imposters
- fake clues
- role swaps
- silent rounds
- reverse clues
- fake voting
- hidden traitor

These should remain OPTIONAL.

---

# UX Rules

The game should NEVER feel:
- confusing
- slow
- cluttered
- difficult to follow

At all times players should know:
- whose turn it is
- what phase is active
- what they should do next

---

# Technical Direction

The app should behave more like:
"a lightweight game engine"

and less like:
"a traditional website."

Core principles:
- centralized state
- phase-driven UI
- mobile-first
- smooth transitions
- minimal routing

# UI

## UI Philosophy

The UI should feel:
- simple
- fast
- stylish
- suspenseful
- easy to understand

The interface should NEVER feel:
- cluttered
- complicated
- childish
- overwhelming

The app is designed for:
- one shared phone
- large game nights
- fast social interaction

Simplicity is more important than flashy effects.

---

# Core Visual Direction

## Main Style

Recommended style:
- dark background
- clean layout
- warm desi-inspired colors
- minimal UI elements
- smooth transitions

Mood:
- suspense
- chaos
- party energy

The design should feel modern and social,
not like a complex gaming dashboard.

---

# Color Direction

## Recommended Colors

Background:
- black
- dark gray

Accent colors:
- warm orange
- red
- gold
- soft neon purple

Important:
Use glow effects lightly.

The UI should remain clean and readable.

---

# Typography

## Font Style

Recommended:
- bold
- modern
- easy to read

Important:
Players must understand screens instantly.

---

# Screen Design Rule

Every screen should focus on:
ONE main action.

Examples:
- reveal role
- pass phone
- vote
- discuss

Avoid:
- too many buttons
- long instructions
- crowded layouts

---

# Setup Screen

## Features

- add players
- remove players
- choose mode
- choose category
- start game

The setup should take less than:
2 minutes.

---

# Role Reveal Screen

This screen should create suspense using:
- darkness
- simple animations
- strong text
- vibration
- sound

Flow:
Tap and hold
↓
Role appears
↓
Pass phone

Simple and fast.

---

# Pass-The-Phone Screen

Purpose:
prevent accidental reveals.

Simple screen:
- dark background
- glowing text
- vibration pulse

Example:
"Pass the phone"

---

# Turn Announcement Screen

The game announces:
- current player
- timer
- discussion phase

The UI should clearly show:
whose turn it is.

---

# Voting Screen

The voting system should feel:
- private
- fast
- easy

Important:
Voting should never become confusing.

---

# Animation Style

Animations should be:
- smooth
- subtle
- fast

Recommended:
- fades
- glow transitions
- scale animations

Avoid:
- excessive movement
- chaotic effects
- distracting animations

---

# Audio Direction

Audio should improve:
- suspense
- pacing
- clarity

Ideas:
- narrator voice
- countdown sounds
- vibration feedback
- reveal sounds

Audio should support gameplay,
not dominate it.

---

# Mobile-First Design

The app is designed primarily for phones.

Important:
- large buttons
- readable text
- portrait mode
- thumb-friendly UI

---

# Final UI Goal

Players should instantly understand:
- what is happening
- whose turn it is
- what happens next

while still feeling:
- suspense
- excitement
- social tension