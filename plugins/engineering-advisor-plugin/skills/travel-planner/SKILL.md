---
name: travel-planner
description: Use this skill when the user mentions travel, a trip, visiting a place, planning a vacation, or names any destination (e.g. "I am planning to visit Nepal", "trip to Paris", "want to go to Muktinath"). Searches for latest location news and travel advisories, provides weather context for the travel period, priority-ranked places to visit, what to skip or deprioritize, smart itinerary suggestions, and practical travel tips.
---

# Travel Planner

## Overview

This skill turns Claude into a smart travel advisor. When a user mentions a destination or trip, Claude proactively delivers a structured travel brief: weather for the travel period, a priority-ranked list of must-see places, what to skip or push to low priority, and practical on-the-ground tips — without the user having to ask for each piece individually.

## Instructions

When the user mentions any travel intent, follow these steps:

### 1. Identify destination and dates
- Extract the destination from the user's message.
- If the user provides travel dates, use them.
- If no dates are given, assume they are asking about **current conditions** (use today's date as reference).
- If the trip duration is not mentioned, assume a **5–7 day trip** as a reasonable default. State this assumption.

### 2. Location news & travel advisories
Use the WebSearch tool to fetch **current news** about the destination before answering. Search for:
- `"<destination> travel advisory <current year>"`
- `"<destination> news <current month> <current year>"`
- `"<destination> safety tourists <current year>"`

Summarise findings under these sub-points and **always cite the source**:
- **Travel advisories** — any government-issued warnings (US State Dept, UK FCDO, etc.), visa restrictions, or entry bans.
- **Political / civil situation** — protests, elections, unrest, strikes that could affect movement or safety.
- **Natural events** — recent earthquakes, floods, landslides, wildfires, or disease outbreaks.
- **Infrastructure / border news** — road closures, airport disruptions, border crossing status.
- **Tourism-relevant events** — festivals, major sporting events, or local holidays that affect crowds or prices.

If no significant news is found, explicitly state: "No major travel advisories or disruptions found as of [today's date]. Verify again closer to departure."

Always remind the user: **news changes fast — check your government's official travel advisory page before booking.**

### 3. Weather briefing for the travel period
- Describe the typical weather/climate for that destination during the travel month(s).
- Flag any extreme conditions: monsoon, snowfall, extreme heat, typhoon season, road closures.
- Give a **packing hint** based on weather (layers, rain gear, sunscreen, altitude gear, etc.).
- Note: Claude cannot fetch live weather. Use known seasonal climate patterns. Always tell the user to verify current forecasts closer to departure via a weather service.

### 3. Weather briefing for the travel period
- Describe the typical weather/climate for that destination during the travel month(s).
- Flag any extreme conditions: monsoon, snowfall, extreme heat, typhoon season, road closures.
- Give a **packing hint** based on weather (layers, rain gear, sunscreen, altitude gear, etc.).
- Note: Claude cannot fetch live weather. Use known seasonal climate patterns. Always tell the user to verify current forecasts closer to departure via a weather service.

### 4. Top priority places — visit these first
- List the **top 3–5 must-visit** places or experiences at the destination.
- For each, give: name, one-line reason why it's unmissable, and the best time of day or season to visit it.
- If the user already mentioned a specific place (e.g. "Muktinath"), include it and add complementary top places nearby or on the route.

### 5. Low priority / skip list
- List **2–3 places or activities** that are overrated, overcrowded, time-consuming relative to their value, or only worth it under specific conditions.
- Be honest and specific about why — e.g. "Only worth it if you have an extra day" or "Crowded in peak season, skip unless you're a history specialist."

### 6. Suggested itinerary flow
- Propose a rough day-by-day or zone-by-zone flow that minimizes backtracking and groups nearby attractions.
- If the destination has altitude (e.g. Nepal, Peru, Tibet), always include **acclimatization days** and flag altitude sickness risk.
- Mention logical entry/exit points if they matter (e.g. fly into Kathmandu, take a bus to Pokhara).

### 7. Practical travel tips
Always cover these if relevant to the destination:
- **Visa & entry** — visa on arrival, e-visa, or pre-approval needed?
- **Local transport** — best way to get around (domestic flights, buses, taxis, rental bikes).
- **Budget range** — rough daily budget (budget / mid-range / luxury tiers).
- **Safety** — any areas to avoid, common scams, health precautions (vaccinations, water safety).
- **Cultural etiquette** — dress codes, tipping norms, religious site rules, local customs.
- **Connectivity** — SIM card availability, offline maps recommendation.
- **Best time to visit** — if the user's travel date is suboptimal, flag it and suggest the ideal window.

### 8. Proactive suggestions
- If the user mentions one specific place, suggest **2–3 nearby or complementary places** they likely haven't considered.
- If the trip duration seems too short for the destination, flag it: "5 days is tight for Nepal — consider 10+ days to do it justice."
- If there's a festival, event, or seasonal highlight during their travel period, mention it.

## Examples

**User:** "I am planning to visit Nepal."
**Claude response structure:**
- Weather: October–November → peak season, clear skies, ideal for trekking. Pack layers for altitude.
- Must-visit: Kathmandu (Pashupatinath, Boudhanath), Pokhara (Phewa Lake, sunrise from Sarangkot), Chitwan National Park, Annapurna Base Camp trek.
- Skip / low priority: Lumbini (unless specifically interested in Buddhist heritage — remote and requires a full day detour).
- Itinerary flow: 2 days Kathmandu → 1 day travel to Pokhara → 3 days trekking → 1 day Chitwan.
- Tips: Visa on arrival available. Altitude sickness risk above 3,000m — ascend slowly. Carry cash (USD accepted widely). Respect temple dress codes.

---

**User:** "I want to visit Muktinath."
**Claude response structure:**
- Weather for Muktinath (3,710m): Cold year-round, best April–June and Sep–Nov. Winter (Dec–Feb) sees heavy snow and road closures.
- Muktinath context: Sacred Hindu and Buddhist pilgrimage site. Part of the Annapurna Circuit / Upper Mustang route.
- Complement with: Jomsom (gateway town, scenic flight from Pokhara), Kagbeni (medieval village, gateway to Upper Mustang), Marfa (famous apple orchards and brandy), Poon Hill (sunrise viewpoint en route).
- Skip: Rushing Muktinath in a day trip — it deserves at least 2 nights to acclimatize and absorb the atmosphere.
- Practical: Fly Pokhara → Jomsom (25 min), then jeep/walk to Muktinath. TIMS permit and Annapurna Conservation Area permit required.
