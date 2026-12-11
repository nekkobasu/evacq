# EvacQ

> An Android disaster center locator with alternative evacuation routes for Quezon City.

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [How the Routing Works](#how-the-routing-works)
- [Technology Stack](#technology-stack)
- [My Contribution](#my-contribution)
- [Project Scope and Limitations](#project-scope-and-limitations)
- [App Demo](#app-demo)

## Overview

EvacQ is a thesis project designed to help users locate nearby evacuation centers and access possible route options during hazardous situations.

The application uses the user's current location, map-based routing, and hazard-point inputs. When the accumulated hazard points along a route exceed the configured threshold, the system generates an alternative route.

EvacQ was developed as a team-based Android application for academic demonstration and evaluation.

## Key Features

- Locate nearby evacuation centers based on the user's current location
- View possible routes to a selected evacuation center
- Generate alternative routes when a route reaches the hazard threshold
- Use A* and Yen's K-Shortest Paths algorithms for route planning
- Send an emergency message to a registered emergency contact
- Display the user's current coordinates in the emergency message
- View daily news retrieved through the Philstar API
- View user account details, including name, phone number, and emergency contact
- Use an interactive map for evacuation-center and route navigation

## Emergency Assistance Feature

The emergency button sends a message to the user's registered emergency contact:

> Help, I need assistance. Current location at (coordinates)

## How the Routing Works

1. The application obtains the user's current location.
2. The system generates possible route options using Yen's K-Shortest Paths algorithm.
3. The user selects an available evacuation center.
4. Hazard points are assigned to affected areas along a route.
5. When the accumulated hazard points exceed the configured threshold, the system generates an alternative route using the hybrid routing approach.

The routes shown by EvacQ are possible navigation options. They do not guarantee that a road is safe or passable during an actual disaster. Users should continue to follow official instructions from local authorities.

## Technology Stack

| Area | Technology |
| --- | --- |
| Mobile application | Kotlin |
| Development environment | Android Studio |
| Backend and database | Supabase |
| Mapping and map data | OpenStreetMap API |
| News service | Philstar API |
| Version control | Git and GitHub |
| Routing algorithms | A* and Yen's K-Shortest Paths |

## My Contribution

As part of the thesis team, I contributed as the frontend developer and UI/UX designer.

My responsibilities included:

- Designing the application's user interface and visual layout
- Planning and implementing the navigation flows between screens
- Contributing to the design of the map, emergency assistance, news, account, and other user-facing screens
- Researching how A* and Yen's K-Shortest Paths algorithms could be combined for hazard-aware route alternatives
- Collaborating with the team on the overall thesis application and project documentation

The backend and database implementation was primarily handled by the thesis leader, while the application was developed collaboratively by the team.

## Project Scope and Limitations

- EvacQ is an Android application focused on Quezon City.
- The application requires location access and an internet connection.
- Route quality depends on the available map, evacuation-center, and hazard data.
- The application does not replace official disaster-response instructions.
- API credentials and private backend configuration are not included in this documentation.

## App Demo

[You can view the app demo through this Google Drive link.](https://drive.google.com/drive/folders/1zBSG30lk7TysSftysn9nEjbuBBVwrnG8?usp=sharing)
