# Badminton Club Night Scheduling App

## Overview

The Badminton Club Night Scheduling App is a management platform designed to help badminton clubs efficiently organize and run club nights.

The application provides tools for club administrators to:
- Manage clubs and members
- Schedule matches
- Assign courts
- Track scores and game history
- Display live game information during club nights

The MVP (Minimum Viable Product) focuses on simplifying manual game coordination while maintaining a smooth experience for both administrators and players.

---

# Features

## Club Management
- Register and manage badminton clubs
- Create and host club nights
- Maintain club information and settings

## Member Repository
- Store and manage player information
- Reuse member profiles across multiple club nights
- Track:
  - Membership status
  - Payment status
  - Casual player participation
- Quickly add existing members to club nights

## Club Night Management
- Create individual club night sessions
- Add members to each club night
- Manage attendance and participation

## Court Management
- Add multiple courts for each club night
- Configure courts as:
  - Doubles (default)
  - Singles
- Assign players to courts manually

## Match Scheduling (MVP)
- Manually create and organize games
- Assign players to active courts
- Prepare upcoming games while current games are running
- Display all active courts and current players on a live screen

## Scoring & Tracking
- Record match results
- Track:
  - Wins
  - Losses
- Maintain history of all games played during a club night

## Game Timer
- Built-in timer for each match
- Helps keep games running on schedule

## Live Display Screen
Real-time display of:
- Court numbers
- Current players
- Match status

Allows admins to prepare the next games while current games are active.

## Database
SQL database used to persist:
- Clubs
- Members
- Club nights
- Courts
- Games
- Scores
- Membership/payment information

---

# MVP Scope

## Included in MVP
- Club registration
- Club night creation
- Member repository
- Manual game scheduling
- Court management
- Live court display
- Match timers
- Score tracking
- SQL database integration

## Not Included in MVP
- Automated matchmaking
- Mobile app support
- Online payments
- Advanced analytics
- Notifications
- Tournament brackets
- Real-time player ranking algorithms

---

# Example Workflow

1. Club admin registers a badminton club
2. Admin creates a new club night
3. Members are added from the member repository
4. Courts are configured for singles or doubles
5. Admin manually creates matches
6. Active games are displayed on the live screen
7. Scores and results are recorded after each game
8. The system tracks player performance throughout the night

---

# Suggested Tech Stack

## Frontend
- React / Next.js
- Tailwind CSS

## Backend
- Node.js / Express

## Database
- PostgreSQL or MySQL

## Real-Time Features
- Socket.IO (optional for live updates)

---

# Future Enhancements

- Automated match balancing
- Skill/ranking system
- Mobile-friendly interface
- QR code check-ins
- Online membership payments
- Tournament mode
- Match history analytics
- Push notifications
- Court queue optimization
- AI-assisted scheduling

---

# Goals

The goal of the application is to:
- Reduce manual administration effort during club nights
- Improve organization and visibility of active games
- Retain player and membership information centrally
- Provide a better experience for both club admins and players
- Create a scalable foundation for future badminton club management features
