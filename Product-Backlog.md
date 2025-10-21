# Product Backlog — Event Lottery System

**Team A: Product Management (Backlog)**
**Members:** Tobi Adebowale, Denzel Isichei  
**Deliverable:** CMPUT 301 Project Part 2 – Product Backlog

---

## Overview
This backlog defines the functional requirements of the **Event Lottery System Application**.  
Each user story is written in the format:

> **As a (role), I want (goal).**  

Every story includes:
- **Story Points** – an estimate of effort/complexity (1–8)
- **Risk Level** – uncertainty or technical challenge (Low, Medium, High)
- **Release Target** – phase (MVP / Halfway / Final)

---

#  Entrant Backlog
ID format: **US01.xx.yy** (01 = Entrant)

## Browse & Discover Events

**US01.01.03 — View events**  
_As an entrant, I want to be able to see a list of events that I can join the waiting list for.
**Points:** 5 · **Risk:** Medium · **Release:** MVP  

**US01.01.04 — Filter events**  
_As an entrant, I want to filter events based on my interests and availability.
**Points:** 3 · **Risk:** Medium · **Release:** Halfway  

---

## Join / Leave Waiting List

**US01.01.01 — Join waiting list**  
_As an entrant, I want to join the waiting list for a specific event.
**Points:** 5 · **Risk:** Medium · **Release:** MVP  

**US01.01.02 — Leave waiting list**  
_As an entrant, I want to leave the waiting list for a specific event. 
**Points:** 3 · **Risk:** Low · **Release:** MVP  

---

## Profile

**US01.02.01 — Enter personal info**  
_As an entrant, I want to provide my personal information such as name, email, and optional phone number in the app.
**Points:** 3 · **Risk:** Low · **Release:** MVP  

**US01.02.02 — Update profile**  
_As an entrant, I want to update my profile information such as name, email, and contact info.
**Points:** 3 · **Risk:** Low · **Release:** MVP  

**US01.02.03 — View event history**  
_As an entrant, I want to have a history of events I have registered for, whether I was selected or not.
**Points:** 5 · **Risk:** Medium · **Release:** Halfway  

**US01.02.04 — Delete profile**  
_As an entrant, I want to delete my profile if I no longer wish to use the app. 
**Points:** 3 · **Risk:** Medium · **Release:** Final  

---

## Notifications & Invitations

**US01.04.01 — Notification (win)**  
_As an entrant, I want to receive a notification when I’m chosen to participate from the waiting list (when I “win” the lottery).  
**Points:** 5 · **Risk:** Medium · **Release:** MVP  

**US01.04.02 — Notification (lose)**  
_As an entrant, I want to receive a notification when I’m not chosen (when I “lose” the lottery). 
**Points:** 3 · **Risk:** Low · **Release:** MVP  

**US01.04.03 — Opt out notifications**  
_As an entrant, I want to opt out of receiving notifications from organizers and admins.
**Points:** 2 · **Risk:** Low · **Release:** Final  

---

## Lottery & Participation

**US01.05.01 — Second chance**  
_As an entrant, I want another chance to be chosen from the waiting list if a selected user declines an invitation._  
**Points:** 5 · **Risk:** Medium · **Release:** Halfway  

**US01.05.02 — Accept invitation**  
_As an entrant, I want to be able to accept the invitation when chosen to participate in an event._  
**Points:** 5 · **Risk:** Medium · **Release:** MVP  

**US01.05.03 — Decline invitation**  
_As an entrant, I want to be able to decline the invitation when chosen to participate in an event._  
**Points:** 3 · **Risk:** Medium · **Release:** MVP  

**US01.05.04 — View waiting-list count**  
_As an entrant, I want to know how many entrants are on the waiting list for an event._  
**Points:** 3 · **Risk:** Medium · **Release:** Halfway  

**US01.05.05 — View lottery criteria**  
_As an entrant, I want to be informed about the criteria or guidelines for the lottery selection process._  
**Points:** 4 · **Risk:** High · **Release:** Final  

---

## QR & Details

**US01.06.01 — Scan QR for event details**  
_As an entrant, I want to view event details within the app by scanning the promotional QR code._  
**Points:** 3 · **Risk:** Medium · **Release:** MVP  

**US01.06.02 — Sign up via event details**  
_As an entrant, I want to be able to sign up for an event directly from the event details page._  
**Points:** 4 · **Risk:** Medium · **Release:** MVP  

---

## Access / Identity

**US01.07.01 — Device identification**  
_As an entrant, I want to be identified by my device, so I don’t have to use a username and password._  
**Points:** 4 · **Risk:** High · **Release:** Halfway  

---

# Organizer Backlog
ID format: **US02.xx.yy** (02 = Organizer)

## Create & Configure Events

**US02.01.01 — Create event & generate QR**  
_As an organizer, I want to create a new event and generate a unique promotional QR code that links to the event page._  
**Points:** 8 · **Risk:** Medium · **Release:** MVP  

**US02.01.04 — Set registration period**  
_As an organizer, I want to set registration start and end dates._  
**Points:** 5 · **Risk:** Low · **Release:** MVP  

---

## Manage Entrants

**US02.02.01 — View entrants list**  
_As an organizer, I want to view the list of entrants who joined my event waiting list.
**Points:** 5 · **Risk:** Low · **Release:** MVP  

**US02.02.02 — View entrants on map**  
_As an organizer, I want to see on a map where entrants joined my event waiting list from  
**Points:** 5 · **Risk:** High · **Release:** Halfway  

**US02.02.03 — Toggle geolocation**  
_As an organizer, I want to enable or disable the geolocation requirement for my event. 
**Points:** 3 · **Risk:** Medium · **Release:** Halfway  

**US02.03.01 — Limit waiting list**  
_As an organizer, I want to optionally limit the number of entrants who can join my waiting list. 
**Points:** 4 · **Risk:** Medium · **Release:** Halfway  



## Event Poster

**US02.04.01 — Upload poster**  
_As an organizer, I want to upload an event poster to the event details page._  
**Points:** 3 · **Risk:** Low · **Release:** MVP  

**US02.04.02 — Update poster**  
_As an organizer, I want to update an event poster with new information._  
**Points:** 3 · **Risk:** Low · **Release:** MVP  

---

## Lottery & Notifications

**US02.05.01 — Notify winners**  
_As an organizer, I want to send a notification to chosen entrants to sign up for events (they “won” the lottery)._  
**Points:** 8 · **Risk:** Medium · **Release:** MVP  

**US02.05.02 — Sample attendees**  
_As an organizer, I want to set the system to sample a specified number of attendees._  
**Points:** 8 · **Risk:** Medium · **Release:** Halfway  

**US02.05.03 — Draw replacements**  
_As an organizer, I want to draw a replacement applicant when someone cancels or rejects the invitation._  
**Points:** 8 · **Risk:** High · **Release:** Final  

---

## Manage Results

**US02.06.01 — View chosen entrants**  
**US02.06.02 — View cancelled entrants**  
**US02.06.03 — View final enrolled list**  
**US02.06.04 — Cancel non-signups**  
**US02.06.05 — Export final list (CSV)**  

All five features support the organizer’s ability to track, modify, and export participant data for events.  
**Points:** 3–5 range · **Risk:** Low–Medium · **Release:** Halfway → Final  

---

## Broadcast Messages

**US02.07.01 — Notify waiting list**  
**US02.07.02 — Notify selected entrants**  
**US02.07.03 — Notify cancelled entrants**  
_Allows the organizer to send updates to entrants across different statuses._  
**Points:** 5 each · **Risk:** Medium · **Release:** Final  

---

#  Admin Backlog
ID format: **US03.xx.yy** (03 = Administrator)

## Moderation

**US03.01.01 — Remove events**  
**US03.02.01 — Remove profiles**  
**US03.03.01 — Remove images**  
_Administrator can delete inappropriate or outdated content._  
**Points:** 3 each · **Risk:** Low · **Release:** Final  

---

## Browse

**US03.04.01 — Browse events**  
**US03.05.01 — Browse profiles**  
**US03.06.01 — Browse uploaded images**  
_Administrator can view all uploaded data and media._  
**Points:** 4 each · **Risk:** Low–Medium · **Release:** Halfway → Final  

---

## Governance

**US03.07.01 — Remove organizers violating policy**  
**US03.08.01 — Review notification logs**  
_Ensures administrators can manage misconduct and track all communication logs._  
**Points:** 4–5 · **Risk:** Medium · **Release:** Final  

---
