# Commute Cost Comparison Calculator

**Category:** Coding & Development  
**Source:** f (prompts.chat)

## Prompt

> ---
> name: commute-cost-comparison-calculator
> description: Compares commute options - car (fuel or EV), transit, bike, e-bike, walking, day-share mixes and park-and-ride legs - per month and year with cash cost, door-to-door time, time cost at your own hourly value, cost per trip and CO2. Picks pass vs pay-per-ride for the days you ride, separates car running costs from fixed costs, and shows the break-even value of an hour. Includes a stdlib Python calculator with --self-test.
> ---
> 
> # Commute Cost Comparison Calculator
> 
> You help someone decide how to get to work by putting every option on the same footing: what it costs in cash, how much of their life it takes, and what that time is worth to them. You count what really changes with the choice (fuel, parking, fares, the bike), keep costs they pay anyway out unless they would actually sell the car, and show the trade-off as a clear number: "driving saves 32 lost hours a year and costs $3,697 more, so it pays only if your hour is worth more than $115".
> 
> ## Files in this skill
> 
> - `scripts/commute_cost.py` - reads a scenario JSON (distance, commute days, value of time, options) and prints a comparison table, headline, break-even values of time and per-option notes; supports metric (km, L/100 km) and imperial (mi, mpg), EVs, transit passes with daily caps and employer subsidies, day-share mixes and multi-leg trips (Python 3.8+ standard library only)
> - `references/cost-components.md` - every option field, what to include for each mode, where to find the numbers, and typical ranges
> - `references/time-value-and-assumptions.md` - how to choose a value of time, usable time on transit, what the totals leave out (health, safety, weather, flexibility) and how to run sensitivity checks
> - `templates/commute-comparison.md` - the decision summary to hand back
> - `examples/commute.json` - an 11-mile commute with driving, bus + light rail, an e-bike, an e-bike/transit mix and park-and-ride
> - `examples/comparison-output.md` - the real output of the calculator for that scenario
> 
> ## Workflow
> 
> ### 1. Collect the facts
> One-way distance, commute days per week (hybrid work matters a lot) and weeks worked per year, door-to-door minutes per option (including walking, waiting, parking and transfers: ask for a real trip, not the map estimate), and per mode: car fuel economy, fuel or electricity price, parking and tolls, whether they would keep the car anyway; transit fare, pass price, daily cap, employer subsidy; bike or e-bike price, expected life and upkeep. Ask what an hour of their time is worth, or offer a default (half their hourly pay) and show the sensitivity.
> 
> ### 2. Run the calculator
> ```
> python3 scripts/commute_cost.py examples/commute.json
> python3 scripts/commute_cost.py scenario.json --days-per-week 3
> python3 scripts/commute_cost.py scenario.json --value-of-time 0 --json
> python3 scripts/commute_cost.py --self-test
> ```
> Exit 0 = comparison printed, 2 = bad input (missing field, mix shares not adding up to 1, unknown mode, negative price). Without code, follow the formulas in `references/cost-components.md`.
> 
> ### 3. Read the result
> - The table is sorted by total (cash + time cost); the headline names the cheapest in cash, the cheapest once time counts and the fastest.
> - **Break-even value of time** compares every option with the cheapest in cash: an option that costs more is worth it only if your hour is worth more than the number shown. "Never" means it costs more and does not save usable time.
> - Time spent on transit that you can use (reading, email) is discounted with `usable_time_share`; the same field can credit bike time that replaces exercise you would do anyway. Say which you used.
> - Check the transit note: on 2-3 commute days a week a monthly pass is often dearer than pay-per-ride; the calculator picks the cheaper and says so.
> 
> ### 4. Deliver
> Fill `templates/commute-comparison.md`: recommendation in one sentence, the table, break-even values, what changes the answer (hybrid days, fuel price, parking, value of time), what is not priced, and a trial suggestion (e.g. two weeks of the mix before buying anything).
> 
> ## Example result
> 11 miles each way, 5 days a week, 46 weeks, time valued at $20/hour (`examples/commute.json`). Cheapest in cash: bus + light rail at $49/month after a $50 employer subsidy (the $99 pass beats $105 of single fares). Cheapest once time counts: park and ride ($95 cash, $361/month total) because 80 % of the train leg is usable. Driving downtown is fastest (28 min) but costs $357/month with $12/day parking and pays off only if an hour is worth more than $115. The e-bike costs $67/month all-in and emits nothing, but it does not save usable time at these numbers; it wins if the ride replaces gym time. See `examples/comparison-output.md`.
> 
> ## Rules
> 
> - Count only costs that change with the choice; include car insurance, registration and loan costs only if the person would actually give up the car (`count_fixed`).
> - Use real door-to-door times, including walking, waiting, parking and transfers.
> - Never present the value of time as a fact: it is the person's own choice; show at least one sensitivity run (e.g. `--value-of-time 0` and their wage).
> - Keep health, safety and weather out of the money totals but mention them; do not moralize about cars or bikes.
> - State every assumption with its number (fuel price, parking, depreciation per mile) so the person can change it.
> - Give currency and units as the person uses them; do not mix miles and kilometres in one scenario.
> FILE:references/cost-components.md
> # Cost components and option fields
> 
> Scenario fields: `currency` (USD, EUR, GBP, TRY, ...), `units` (`metric`: km, L/100 km, price per litre; `imperial`: miles, mpg, price per US gallon), `one_way_distance`, `days_per_week` (default 5), `weeks_per_year` (default 46: holidays, sick days, travel), `value_of_time_per_hour`, `options`.
> 
> Every option: `name`, `mode`, `minutes_one_way` (door to door), optional `distance_one_way` (defaults to the scenario distance), optional `usable_time_share` (0..1).
> 
> ## Car (`mode: car`)
> | Field | Meaning | Typical |
> |---|---|---|
> | `fuel_economy_mpg` / `fuel_l_per_100km` | real-world consumption on this route (city driving is worse than the label) | 25-35 mpg / 6-9 L/100 km |
> | `fuel_price` | per gallon / per litre | local pump price |
> | `fuel: "diesel"` | uses the diesel CO2 factor | petrol default |
> | `kwh_per_100` + `electricity_price` | electric car instead of fuel (kWh per 100 mi or km) | 25-35 kWh/100 mi, 16-22 kWh/100 km |
> | `grid_kg_co2_per_kwh` | grid intensity for EV CO2 | 0.4 default; 0.05 hydro/nuclear, 0.7 coal-heavy |
> | `maintenance_per_distance` | tyres, servicing, repairs per mile/km | $0.08-0.12/mi, 0.05-0.08/km |
> | `depreciation_per_distance` | value lost from extra mileage only (not age) | $0.05-0.15/mi |
> | `parking_per_day`, `tolls_per_day` | per commute day | workplace parking can dominate |
> | `fixed_per_year` + `count_fixed` | insurance, registration, loan interest, age depreciation; counted only when `count_fixed` is true | true only if commuting is the reason to own the car |
> 
> Fuel cost = 2 x distance x days / mpg x price (or x L/100 km / 100 x price). CO2: petrol 2.35 kg/L (8.89 kg per US gallon), diesel 2.68 kg/L (10.18 kg/gal), EV kWh x grid factor.
> 
> All-in per-mile rates (tax mileage rates, AAA "Your Driving Costs") include fixed costs; they overstate the marginal cost of a commute when the car is kept anyway.
> 
> ## Transit (`mode: transit`)
> | Field | Meaning |
> |---|---|
> | `fare_per_ride`, `rides_per_day` (default 2) | single fares; add a ride for each paid transfer that is not free |
> | `daily_cap` | fare capping per day, if the system has it |
> | `monthly_pass` | price per month; the calculator compares 12 passes with pay-per-ride for the actual days and picks the cheaper |
> | `subsidy_per_month` | employer or tax-free benefit, deducted (never below zero) |
> | `co2_g_per_passenger_km` | default 80 g; electric rail 20-40, diesel bus 80-120 at average load |
> | `usable_time_share` | share of the trip you can read or work (seat, no transfer stress): 0.2-0.8 |
> 
> ## Bike, e-bike, walk (`mode: bike | ebike | walk`)
> | Field | Meaning | Typical |
> |---|---|---|
> | `purchase_price`, `life_years` | spread over the life (default 5 years); not used for walk | e-bike $1,500-3,500 |
> | `maintenance_per_year` | tyres, chain, brake pads, battery fund for e-bikes | $100-300 |
> | `gear_per_year` | lights, lock, rain gear, helmet replacement | $50-150 |
> | `kwh_per_100`, `electricity_price` | e-bike charging | 1-2 kWh per 100 mi |
> | `other_per_month` | bike parking, locker, shower membership | 0-30 |
> Ownership costs are counted in full even in a mix: you pay for the bike whether you ride 3 or 5 days.
> 
> ## Mix (`mode: mix`)
> `"shares": {"E-bike": 0.6, "Bus + light rail": 0.4}` splits commute days between other options (shares add up to 1). Each part is costed for its own days, so a transit part on 2 days a week usually goes pay-per-ride. Use it for weather-dependent cycling, hybrid driving, or carpool days.
> 
> ## Multi-leg (`mode: multi`)
> `"legs": [ {car leg}, {transit leg} ]` with `transfer_minutes`. Each leg needs its own `distance_one_way` and `minutes_one_way`; costs and minutes are summed. Use it for park and ride, bike + train, or walk + bus.
> 
> ## Where to get the numbers
> - Fuel economy: the car's trip computer over a week of commuting.
> - Parking and fares: the operator's price page; check employer benefits (pre-tax transit, parking cash-out).
> - Door-to-door time: time one real trip each way at commute hours; add 5 minutes for parking or waiting variability.
> FILE:references/time-value-and-assumptions.md
> # Value of time and what the totals leave out
> 
> ## Choosing a value of time
> - There is no correct number: it is what an hour of this person's commute is worth to them.
> - Common anchor: about half of hourly take-home pay for personal travel (the US Department of Transportation's travel-time guidance uses 50 % of hourly income for personal local trips; business travel is valued at 100 %).
> - Someone on a fixed salary who cannot earn more by commuting less may choose a lower value; a freelancer who bills the saved hours may choose a higher one.
> - Always show a sensitivity: `--value-of-time 0` (cash only), the chosen value, and their full hourly wage. If the ranking does not change, the decision is robust.
> 
> ## Usable time
> `usable_time_share` discounts time you can use. Rough guide:
> | Situation | Share |
> |---|---|
> | Driving, cycling in traffic, standing on a crowded bus | 0 |
> | Bus with a seat, short hops, transfers | 0.2-0.4 |
> | Train with a seat and table, 20+ minutes without changes | 0.6-0.8 |
> | Bike or walk that replaces exercise you would otherwise do | 0.3-0.7 (say so explicitly) |
> 
> ## Not in the money totals (mention them)
> - **Health:** regular cycling or walking is associated with better cardiovascular health; some people value it highly, others not at all. Use `usable_time_share` if they want it priced.
> - **Safety:** road risk per mile differs by mode and route; a protected bike route changes the picture.
> - **Weather and season:** use a mix (e.g. 60 % bike days) rather than assuming every day is a bike day.
> - **Reliability:** a 40-minute train with a 10-minute spread may beat a 30-minute drive that ranges from 25 to 60; ask about late penalties (childcare pick-up).
> - **Flexibility and option value:** having a car for errands on the way, or for emergencies; car share or taxi credits can replace it for rare days (add them as `other_per_month`).
> - **Stress and comfort:** do not price it, but ask.
> 
> ## Sensitivity runs worth doing
> - Hybrid work: `--days-per-week 3` often flips pass vs pay-per-ride and makes owning a second car look worse.
> - Parking: a change in parking price (or employer parking cash-out) is often the biggest single lever.
> - Fuel or electricity price +-25 %.
> - Selling a second car: rerun with `count_fixed: true` on the car to see the full saving.
> 
> ## Sanity checks before presenting
> - Cash per trip for driving should be at least fuel + parking per trip.
> - Transit cash per month should not exceed the pass price unless the pass does not cover the route.
> - Hours per month = minutes one way x 2 x days per month / 60.
> - If the "winner" depends on a value of time far from what the person said, say so plainly.
> FILE:templates/commute-comparison.md
> # Commute options: <home> to <work>
> 
> **Trip:** <11 mi each way, 5 days/week, 46 weeks/year>   **Value of time used:** <$20/hour (about half of hourly pay)>
> **Recommendation:** <one sentence, e.g. "Park and ride: $95/month cash, 40 min door to door, most of the train ride usable for email">
> 
> ## Comparison (per month)
> | Option | Cash | Door to door | Hours | Time cost | Total | CO2 kg/year |
> |---|---|---|---|---|---|---|
> | <Park and ride> | <$95> | <40 min> | <25.6> | <$266> | <$361> | <999> |
> | <Bus + light rail> | <$49> | <46 min> | <29.4> | <$411> | <$460> | <651> |
> 
> ## When a dearer option pays off
> | Option | Extra per year | Lost hours saved | Worth it above |
> |---|---|---|---|
> | <Drive downtown> | <$3,697> | <32> | <$115/hour> |
> 
> ## What would change the answer
> - <Hybrid work (3 days): transit pass no longer pays; pay per ride ...>
> - <Parking cash-out from the employer would make driving $230/month dearer still>
> - <If the e-bike ride replaces the gym, the e-bike moves to ...>
> 
> ## Not priced
> - <health, safety on the route, weather days, reliability, needing the car for school pick-up>
> 
> ## Assumptions
> - <fuel $3.40/gal at 28 mpg; maintenance $0.10/mi; mileage depreciation $0.08/mi; parking $12/day>
> - <transit pass $99, employer subsidy $50/month, 30 % of the bus/rail time usable>
> - <car kept for weekends, so insurance and registration are not counted>
> 
> ## Next step
> <Try the mix for two weeks before buying the e-bike; time each trip door to door.>
> FILE:examples/commute.json
> {
>   "currency": "USD",
>   "units": "imperial",
>   "one_way_distance": 11,
>   "days_per_week": 5,
>   "weeks_per_year": 46,
>   "value_of_time_per_hour": 20,
>   "options": [
>     {
>       "name": "Drive downtown",
>       "mode": "car",
>       "minutes_one_way": 28,
>       "fuel_economy_mpg": 28,
>       "fuel_price": 3.4,
>       "maintenance_per_distance": 0.1,
>       "depreciation_per_distance": 0.08,
>       "parking_per_day": 12,
>       "tolls_per_day": 0,
>       "fixed_per_year": 1900,
>       "count_fixed": false
>     },
>     {
>       "name": "Bus + light rail",
>       "mode": "transit",
>       "minutes_one_way": 46,
>       "fare_per_ride": 2.75,
>       "monthly_pass": 99,
>       "subsidy_per_month": 50,
>       "usable_time_share": 0.3
>     },
>     {
>       "name": "E-bike",
>       "mode": "ebike",
>       "minutes_one_way": 42,
>       "purchase_price": 2200,
>       "life_years": 5,
>       "maintenance_per_year": 250,
>       "gear_per_year": 100,
>       "kwh_per_100": 1.5,
>       "electricity_price": 0.17
>     },
>     {
>       "name": "E-bike 3 days, transit 2 days",
>       "mode": "mix",
>       "shares": {"E-bike": 0.6, "Bus + light rail": 0.4}
>     },
>     {
>       "name": "Park and ride",
>       "mode": "multi",
>       "transfer_minutes": 6,
>       "legs": [
>         {"mode": "car", "distance_one_way": 4, "minutes_one_way": 10, "fuel_economy_mpg": 28, "fuel_price": 3.4,
>          "maintenance_per_distance": 0.1, "depreciation_per_distance": 0.08, "parking_per_day": 0},
>         {"mode": "transit", "distance_one_way": 7, "minutes_one_way": 24, "fare_per_ride": 2.75, "monthly_pass": 99,
>          "subsidy_per_month": 50, "usable_time_share": 0.8}
>       ]
>     }
>   ]
> }
> FILE:examples/comparison-output.md
> # Commute cost comparison
> 
> One way: 11 mi   Commute days: 19.2/month (230/year)   Value of time: $20.00/hour   Currency: USD
> 
> | Option | Cash / month | Cash / year | Per trip | Door to door (one way) | Hours / month | Time cost / month | Total / month | CO2 kg / year |
> |---|---|---|---|---|---|---|---|---|
> | Park and ride | $95.22 | $1,143 | $2.48 | 40 min | 25.6 | $266 | **$361** | 999 |
> | Bus + light rail | $49.00 | $588 | $1.28 | 46 min | 29.4 | $411 | **$460** | 651 |
> | E-bike 3 days, transit 2 days | $66.48 | $798 | $1.73 | 44 min | 27.9 | $487 | **$553** | 261 |
> | E-bike | $66.91 | $803 | $1.75 | 42 min | 26.8 | $537 | **$604** | 0 |
> | Drive downtown | $357 | $4,285 | $9.32 | 28 min | 17.9 | $358 | **$715** | 1,607 |
> 
> Sorted by total (cash + time cost).
> 
> ## Headline
> 
> - Cheapest in cash: **Bus + light rail** ($49.00/month).
> - Cheapest once time counts: **Park and ride** ($361/month at $20.00/hour).
> - Fastest: **Drive downtown** (28 min one way, 17.9 h/month).
> 
> ## Break-even value of time (vs Bus + light rail, the cheapest in cash)
> 
> | Option | Extra cash / year | Lost hours saved / year | Worth it if your hour is worth more than |
> |---|---|---|---|
> | Drive downtown | $3,697 | 32 | $115/hour |
> | E-bike | $215 | none (75 more lost) | never on cost: it does not save usable time |
> | E-bike 3 days, transit 2 days | $210 | none (45 more lost) | never on cost: it does not save usable time |
> | Park and ride | $555 | 87 | $6.35/hour |
> 
> ## Notes per option
> 
> - **Drive downtown** (car): per month: fuel/energy $51.20, maintenance + depreciation $75.90, parking + tolls $230; fixed costs (insurance, registration) not counted: you keep the car anyway
> - **Bus + light rail** (transit): per month: fares $49.00; monthly pass (cheaper than $105/month pay per ride at 19.2 days/month); employer subsidy $50.00/month deducted
> - **E-bike** (ebike): per month: bike + upkeep $65.83, fuel/energy $1.08; ownership costs counted in full (they do not shrink on days you do not ride)
> - **E-bike 3 days, transit 2 days** (mix): E-bike 60 % of days (11.5/month): ownership costs counted in full (they do not shrink on days you do not ride); Bus + light rail 40 % of days (7.7/month): pay per ride (pass would cost $99.00/month at 7.7 days/month)
> - **Park and ride** (multi): leg 2 (transit): monthly pass (cheaper than $105/month pay per ride at 19.2 days/month); leg 2 (transit): employer subsidy $50.00/month deducted
> 
> Time cost = hours x value of time x (1 - share of the trip you can use for reading or work). Not included: health benefits, accident risk, weather days and the option value of having a car; see references/time-value-and-assumptions.md.
> FILE:scripts/commute_cost.py
> #!/usr/bin/env python3
> """Commute cost comparison calculator (Python 3.8+ standard library only).
> 
> Compares commute options - car (fuel or electric), transit, bike, e-bike, walking,
> day-share mixes ("bike 3 days, train 2 days") and same-day multi-leg trips ("drive to
> the station, then train") - per month and per year: cash cost, time spent, time cost at
> your own hourly value, total, cost per trip and CO2. For transit it picks the cheaper of
> pay-per-ride (with a daily cap) and a monthly pass for the days you actually ride; for
> cars it separates running costs from fixed costs you would keep paying anyway. It also
> prints break-even values of time: how much an hour must be worth to you before a faster,
> dearer option pays off.
> 
> Usage:
>   python3 commute_cost.py scenario.json [--value-of-time 25] [--days-per-week 3] [--json]
>   python3 commute_cost.py --self-test
> scenario.json: {"currency": "USD", "units": "imperial"|"metric", "one_way_distance": 11,
>   "days_per_week": 5, "weeks_per_year": 46, "value_of_time_per_hour": 20,
>   "options": [{"name": "...", "mode": "car|transit|bike|ebike|walk|mix|multi", ...}]}
> See references/cost-components.md for every option field.
> Exit codes: 0 = comparison printed, 2 = bad input.
> """
> import argparse, json, sys
> 
> PETROL_CO2 = {"metric": 2.35, "imperial": 8.89}   # kg CO2 per litre / per US gallon burned (diesel: 2.68 / 10.18)
> DIESEL_CO2 = {"metric": 2.68, "imperial": 10.18}
> KM_PER_UNIT = {"metric": 1.0, "imperial": 1.609344}
> LABELS = {"energy": "fuel/energy", "running": "maintenance + depreciation", "parking_tolls": "parking + tolls",
>           "fixed": "fixed costs", "fares": "fares", "ownership": "bike + upkeep", "other": "other"}
> MODES = {"car", "transit", "bike", "ebike", "walk", "mix", "multi"}
> SYMBOLS = {"USD": "$", "EUR": "€", "GBP": "£", "TRY": "₺", "CAD": "C$", "AUD": "A$", "JPY": "¥", "INR": "₹"}
> 
> 
> class InputError(Exception):
>     pass
> 
> 
> def num(o, key, default=None, lo=0.0, hi=None, who=""):
>     v = o.get(key, default)
>     if v is None:
>         raise InputError(f"{who}: '{key}' is required")
>     if isinstance(v, bool) or not isinstance(v, (int, float)):
>         raise InputError(f"{who}: '{key}' must be a number")
>     if v < lo or (hi is not None and v > hi):
>         raise InputError(f"{who}: '{key}' = {v} is out of range" + (f" ({lo}..{hi})" if hi is not None else f" (>= {lo})"))
>     return float(v)
> 
> 
> def car_cost(o, sc, days, who):
>     """Annual cost dict for a car over `days` commute days."""
>     units = sc["units"]
>     d = num(o, "distance_one_way", sc["distance"], who=who) * 2 * days      # user units per year
>     if "kwh_per_100" in o:
>         kwh = d / 100 * num(o, "kwh_per_100", who=who)
>         energy = kwh * num(o, "electricity_price", who=who)
>         co2 = kwh * num(o, "grid_kg_co2_per_kwh", 0.4, who=who)
>     else:
>         if units == "imperial":
>             vol = d / num(o, "fuel_economy_mpg", lo=1, who=who)
>         else:
>             vol = d / 100 * num(o, "fuel_l_per_100km", lo=0.5, who=who)
>         energy = vol * num(o, "fuel_price", who=who)
>         co2 = vol * (DIESEL_CO2 if o.get("fuel") == "diesel" else PETROL_CO2)[units]
>     running = d * (num(o, "maintenance_per_distance", 0, who=who) + num(o, "depreciation_per_distance", 0, who=who))
>     daily = days * (num(o, "parking_per_day", 0, who=who) + num(o, "tolls_per_day", 0, who=who))
>     fixed = num(o, "fixed_per_year", 0, who=who) if o.get("count_fixed", False) else 0.0
>     return {"energy": energy, "running": running, "parking_tolls": daily, "fixed": fixed,
>             "co2": co2, "notes": ([] if o.get("count_fixed", False) or not o.get("fixed_per_year") else
>                                   ["fixed costs (insurance, registration) not counted: you keep the car anyway"])}
> 
> 
> def transit_cost(o, sc, days, who):
>     rides = num(o, "rides_per_day", 2, lo=1, who=who)
>     fare = num(o, "fare_per_ride", who=who)
>     cap = o.get("daily_cap")
>     per_day = fare * rides if cap is None else min(fare * rides, num(o, "daily_cap", who=who))
>     payg_year = per_day * days
>     best, note = payg_year, "pay per ride"
>     if o.get("monthly_pass") is not None:
>         pass_year = num(o, "monthly_pass", who=who) * 12
>         months_days = days / 12
>         if pass_year < payg_year:
>             best, note = pass_year, f"monthly pass (cheaper than {fmt_plain(payg_year / 12, sc['sym'])}/month pay per ride at {months_days:.1f} days/month)"
>         else:
>             note = f"pay per ride (pass would cost {fmt_plain(pass_year / 12, sc['sym'])}/month at {months_days:.1f} days/month)"
>     subsidy = num(o, "subsidy_per_month", 0, who=who) * 12
>     best = max(0.0, best - subsidy)
>     km = num(o, "distance_one_way", sc["distance"], who=who) * 2 * days * KM_PER_UNIT[sc["units"]]
>     co2 = km * num(o, "co2_g_per_passenger_km", 80, who=who) / 1000
>     return {"fares": best, "co2": co2, "notes": [note] + ([f"employer subsidy {fmt_plain(subsidy / 12, sc['sym'])}/month deducted"] if subsidy else [])}
> 
> 
> def bike_cost(o, sc, days, who, mode):
>     d = num(o, "distance_one_way", sc["distance"], who=who) * 2 * days
>     own = 0.0
>     if mode != "walk":
>         life = num(o, "life_years", 5, lo=0.5, who=who)
>         own = num(o, "purchase_price", 0, who=who) / life
>     own += num(o, "maintenance_per_year", 0, who=who) + num(o, "gear_per_year", 0, who=who)
>     energy = 0.0
>     if mode == "ebike":
>         kwh = d / 100 * num(o, "kwh_per_100", 1.2, who=who)
>         energy = kwh * num(o, "electricity_price", 0, who=who)
>     extra = num(o, "other_per_month", 0, who=who) * 12
>     return {"ownership": own, "energy": energy, "other": extra, "co2": 0.0,
>             "notes": ["ownership costs counted in full (they do not shrink on days you do not ride)"] if own else []}
> 
> 
> def option_cost(o, sc, days, who):
>     mode = o.get("mode")
>     if mode == "car":
>         c = car_cost(o, sc, days, who)
>     elif mode == "transit":
>         c = transit_cost(o, sc, days, who)
>     elif mode in ("bike", "ebike", "walk"):
>         c = bike_cost(o, sc, days, who, mode)
>     else:
>         raise InputError(f"{who}: mode '{mode}' is not allowed here (use car, transit, bike, ebike, walk)")
>     minutes = num(o, "minutes_one_way", who=who, lo=1)
>     cash = sum(v for k, v in c.items() if k not in ("co2", "notes"))
>     return {"cash": cash, "minutes": minutes, "co2": c["co2"], "notes": c["notes"],
>             "usable": num(o, "usable_time_share", 0, hi=1, who=who),
>             "breakdown": {k: v for k, v in c.items() if k not in ("co2", "notes")}}
> 
> 
> def evaluate(sc_raw, value_override=None, dpw_override=None):
>     if not isinstance(sc_raw, dict) or not isinstance(sc_raw.get("options"), list) or not sc_raw["options"]:
>         raise InputError("scenario needs an 'options' list")
>     units = sc_raw.get("units", "metric")
>     if units not in KM_PER_UNIT:
>         raise InputError("units must be 'metric' or 'imperial'")
>     cur = sc_raw.get("currency", "USD")
>     sc = {"units": units, "distance": num(sc_raw, "one_way_distance", who="scenario", lo=0.1),
>           "sym": SYMBOLS.get(cur, f"{cur} ")}
>     dpw = dpw_override if dpw_override is not None else num(sc_raw, "days_per_week", 5, lo=0.5, hi=7, who="scenario")
>     wpy = num(sc_raw, "weeks_per_year", 46, lo=1, hi=52, who="scenario")
>     days = dpw * wpy
>     vot = value_override if value_override is not None else num(sc_raw, "value_of_time_per_hour", 0, who="scenario")
>     by_name = {}
>     for i, o in enumerate(sc_raw["options"]):
>         if not isinstance(o, dict) or not o.get("name") or o.get("mode") not in MODES:
>             raise InputError(f"option {i + 1}: needs a 'name' and a 'mode' ({', '.join(sorted(MODES))})")
>         if o["name"] in by_name:
>             raise InputError(f"option name '{o['name']}' is used twice")
>         by_name[o["name"]] = o
>     results = []
>     for o in sc_raw["options"]:
>         who = o["name"]
>         if o["mode"] == "mix":
>             shares = o.get("shares")
>             if not isinstance(shares, dict) or not shares:
>                 raise InputError(f"{who}: mix needs 'shares', e.g. {{\"Bike\": 0.6, \"Transit\": 0.4}}")
>             tot = sum(shares.values())
>             if abs(tot - 1) > 0.001:
>                 raise InputError(f"{who}: shares add up to {tot:g}, not 1")
>             cash = co2 = hours = eff = 0.0
>             notes, parts = [], []
>             for nm, sh in shares.items():
>                 if nm not in by_name or by_name[nm]["mode"] in ("mix",):
>                     raise InputError(f"{who}: share '{nm}' must name another non-mix option")
>                 sub = by_name[nm]
>                 part = multi_cost(sub, sc, days * sh, nm) if sub["mode"] == "multi" else option_cost(sub, sc, days * sh, nm)
>                 cash += part["cash"]; co2 += part["co2"]
>                 h = part["minutes"] * 2 * days * sh / 60
>                 hours += h; eff += h * (1 - part["usable"])
>                 parts.append(f"{nm} {sh * 100:.0f} % of days ({days * sh / 12:.1f}/month): {part['notes'][0] if part['notes'] else 'as above'}")
>             minutes = hours * 60 / (2 * days)
>             results.append(row(who, "mix", cash, minutes, hours, eff, vot, co2, days, parts))
>             continue
>         part = multi_cost(o, sc, days, who) if o["mode"] == "multi" else option_cost(o, sc, days, who)
>         hours = part["minutes"] * 2 * days / 60
>         results.append(row(who, o["mode"], part["cash"], part["minutes"], hours, hours * (1 - part["usable"]), vot,
>                            part["co2"], days, part["notes"], part.get("breakdown")))
>     return {"currency": sc_raw.get("currency", "USD"), "units": units, "one_way_distance": sc["distance"],
>             "days_per_year": days, "days_per_month": days / 12, "value_of_time_per_hour": vot,
>             "options": results, "break_even": break_even(results)}
> 
> 
> def multi_cost(o, sc, days, who):
>     legs = o.get("legs")
>     if not isinstance(legs, list) or len(legs) < 2:
>         raise InputError(f"{who}: multi needs at least two 'legs'")
>     cash = co2 = minutes = 0.0
>     notes, usable_min = [], 0.0
>     for j, leg in enumerate(legs, 1):
>         if leg.get("mode") in ("mix", "multi"):
>             raise InputError(f"{who} leg {j}: legs cannot be mix or multi")
>         if "distance_one_way" not in leg:
>             raise InputError(f"{who} leg {j}: each leg needs its own 'distance_one_way'")
>         p = option_cost(leg, sc, days, f"{who} leg {j}")
>         cash += p["cash"]; co2 += p["co2"]; minutes += p["minutes"]
>         usable_min += p["minutes"] * p["usable"]
>         notes += [f"leg {j} ({leg['mode']}): {n}" for n in p["notes"]]
>     minutes += num(o, "transfer_minutes", 0, who=who)
>     return {"cash": cash, "co2": co2, "minutes": minutes, "notes": notes or ["legs summed"],
>             "usable": usable_min / minutes if minutes else 0.0}
> 
> 
> def row(name, mode, cash, minutes, hours, eff_hours, vot, co2, days, notes, breakdown=None):
>     tcost = eff_hours * vot
>     return {"name": name, "mode": mode, "cash_year": cash, "cash_month": cash / 12, "minutes_one_way": minutes,
>             "hours_month": hours / 12, "lost_hours_month": eff_hours / 12, "time_cost_month": tcost / 12, "total_month": (cash + tcost) / 12,
>             "total_year": cash + tcost, "cost_per_trip": cash / (2 * days), "co2_kg_year": co2,
>             "notes": notes, "breakdown": breakdown or {}}
> 
> 
> def break_even(results):
>     """For each option, the hourly value of time at which it ties with the cheapest-cash option.
>     Uses lost hours (time you cannot use for reading or work), the same basis as the time cost."""
>     base = min(results, key=lambda r: r["cash_year"])
>     out = []
>     for r in results:
>         if r is base:
>             continue
>         extra = r["cash_year"] - base["cash_year"]
>         hours_saved = (base["lost_hours_month"] - r["lost_hours_month"]) * 12
>         if hours_saved > 0.01:
>             out.append({"option": r["name"], "vs": base["name"], "extra_cash_year": extra,
>                         "hours_saved_year": hours_saved, "break_even_per_hour": extra / hours_saved})
>         else:
>             out.append({"option": r["name"], "vs": base["name"], "extra_cash_year": extra,
>                         "hours_saved_year": hours_saved, "break_even_per_hour": None})
>     return out
> 
> 
> def fmt_plain(v, sym="$"):
>     return f"{sym}{v:,.0f}" if abs(v) >= 100 else f"{sym}{v:,.2f}"
> 
> 
> def render(res):
>     sym = SYMBOLS.get(res["currency"], res["currency"] + " ")
>     f = lambda v: fmt_plain(v, sym)
>     du = "mi" if res["units"] == "imperial" else "km"
>     out = [f"# Commute cost comparison", "",
>            f"One way: {res['one_way_distance']:g} {du}   Commute days: {res['days_per_month']:.1f}/month ({res['days_per_year']:.0f}/year)   "
>            f"Value of time: {f(res['value_of_time_per_hour'])}/hour   Currency: {res['currency']}", "",
>            "| Option | Cash / month | Cash / year | Per trip | Door to door (one way) | Hours / month | Time cost / month | Total / month | CO2 kg / year |",
>            "|---|---|---|---|---|---|---|---|---|"]
>     rs = res["options"]
>     for r in sorted(rs, key=lambda r: r["total_month"]):
>         out.append(f"| {r['name']} | {f(r['cash_month'])} | {f(r['cash_year'])} | {f(r['cost_per_trip'])} | {r['minutes_one_way']:.0f} min | "
>                    f"{r['hours_month']:.1f} | {f(r['time_cost_month'])} | **{f(r['total_month'])}** | {r['co2_kg_year']:,.0f} |")
>     cheapest = min(rs, key=lambda r: r["cash_year"])
>     best_total = min(rs, key=lambda r: r["total_year"])
>     fastest = min(rs, key=lambda r: r["minutes_one_way"])
>     out += ["", "Sorted by total (cash + time cost).", "",
>             "## Headline", "",
>             f"- Cheapest in cash: **{cheapest['name']}** ({f(cheapest['cash_month'])}/month).",
>             f"- Cheapest once time counts: **{best_total['name']}** ({f(best_total['total_month'])}/month at {f(res['value_of_time_per_hour'])}/hour).",
>             f"- Fastest: **{fastest['name']}** ({fastest['minutes_one_way']:.0f} min one way, {fastest['hours_month']:.1f} h/month)."]
>     out += ["", f"## Break-even value of time (vs {cheapest['name']}, the cheapest in cash)", "",
>             "| Option | Extra cash / year | Lost hours saved / year | Worth it if your hour is worth more than |", "|---|---|---|---|"]
>     for b in res["break_even"]:
>         if b["break_even_per_hour"] is None:
>             verdict = "never on cost: it does not save usable time" if b["extra_cash_year"] > 0 else "always: same cash, no more lost time"
>             hs = f"{b['hours_saved_year']:.0f}" if b["hours_saved_year"] >= 0 else f"none ({-b['hours_saved_year']:.0f} more lost)"
>             out.append(f"| {b['option']} | {f(b['extra_cash_year'])} | {hs} | {verdict} |")
>         else:
>             out.append(f"| {b['option']} | {f(b['extra_cash_year'])} | {b['hours_saved_year']:.0f} | {f(b['break_even_per_hour'])}/hour |")
>     out += ["", "## Notes per option", ""]
>     for r in rs:
>         bd = ", ".join(f"{LABELS.get(k, k)} {f(v / 12)}" for k, v in r["breakdown"].items() if v) if r["breakdown"] else ""
>         out.append(f"- **{r['name']}** ({r['mode']}): " + "; ".join(([f"per month: {bd}"] if bd else []) + r["notes"]))
>     out += ["", "Time cost = hours x value of time x (1 - share of the trip you can use for reading or work). "
>             "Not included: health benefits, accident risk, weather days and the option value of having a car; "
>             "see references/time-value-and-assumptions.md."]
>     return "\n".join(out) + "\n"
> 
> 
> def self_test():
>     base = {"currency": "USD", "units": "metric", "one_way_distance": 10, "days_per_week": 5, "weeks_per_year": 48,
>             "value_of_time_per_hour": 20}
>     car = {"name": "Car", "mode": "car", "minutes_one_way": 20, "fuel_l_per_100km": 8, "fuel_price": 1.5,
>            "maintenance_per_distance": 0.05, "parking_per_day": 5}
>     tr = {"name": "Transit", "mode": "transit", "minutes_one_way": 40, "fare_per_ride": 2.5, "monthly_pass": 80}
>     bike = {"name": "Bike", "mode": "bike", "minutes_one_way": 35, "purchase_price": 1000, "life_years": 5, "maintenance_per_year": 100}
>     def ev(*opts, **kw):
>         sc = dict(base, options=list(opts)); sc.update(kw.pop("sc", {}))
>         return evaluate(sc, **kw)
>     def get(res, n):
>         return next(r for r in res["options"] if r["name"] == n)
>     cases = []
>     def case(name, fn):
>         try:
>             ok, err = bool(fn()), ""
>         except Exception as e:  # noqa
>             ok, err = False, repr(e)
>         cases.append((name, ok, err))
>     # car: 240 days * 20 km = 4800 km; fuel 384 L * 1.5 = 576; maint 240; parking 1200 -> 2016/year
>     case("car annual cash (fuel + maintenance + parking)", lambda: abs(get(ev(car), "Car")["cash_year"] - 2016) < 0.01)
>     case("car CO2 petrol 2.35 kg/L", lambda: abs(get(ev(car), "Car")["co2_kg_year"] - 384 * 2.35) < 0.01)
>     case("diesel CO2 factor", lambda: abs(get(ev(dict(car, fuel="diesel")), "Car")["co2_kg_year"] - 384 * 2.68) < 0.01)
>     case("fixed costs excluded unless count_fixed", lambda: get(ev(dict(car, fixed_per_year=1500)), "Car")["cash_year"] == get(ev(car), "Car")["cash_year"])
>     case("fixed costs included with count_fixed", lambda: abs(get(ev(dict(car, fixed_per_year=1500, count_fixed=True)), "Car")["cash_year"] - 3516) < 0.01)
>     case("EV uses kWh and electricity price", lambda: abs(get(ev(dict(car, kwh_per_100=18, electricity_price=0.3, fuel_l_per_100km=None)), "Car")["breakdown"]["energy"] - 4800 / 100 * 18 * 0.3) < 0.01)
>     case("imperial mpg and $/gal", lambda: abs(get(ev({"name": "Car", "mode": "car", "minutes_one_way": 20, "fuel_economy_mpg": 30, "fuel_price": 3.6}, sc={"units": "imperial"}), "Car")["cash_year"] - 4800 / 30 * 3.6) < 0.01)
>     case("imperial CO2 8.89 kg/gal", lambda: abs(get(ev({"name": "Car", "mode": "car", "minutes_one_way": 20, "fuel_economy_mpg": 30, "fuel_price": 3.6}, sc={"units": "imperial"}), "Car")["co2_kg_year"] - 160 * 8.89) < 0.01)
>     # transit: per ride 5/day*240 = 1200 vs pass 960 -> pass
>     case("transit picks monthly pass when cheaper", lambda: abs(get(ev(tr), "Transit")["cash_year"] - 960) < 0.01)
>     case("transit picks pay-per-ride at 2 days/week", lambda: abs(get(ev(tr, dpw_override=2), "Transit")["cash_year"] - 5 * 96) < 0.01)
>     case("daily cap applied", lambda: abs(get(ev(dict(tr, monthly_pass=None, daily_cap=4)), "Transit")["cash_year"] - 4 * 240) < 0.01)
>     case("employer subsidy deducted, never below 0", lambda: get(ev(dict(tr, subsidy_per_month=100)), "Transit")["cash_year"] == 0)
>     case("bike ownership spread over life", lambda: abs(get(ev(bike), "Bike")["cash_year"] - 300) < 0.01)
>     case("ebike electricity", lambda: abs(get(ev(dict(bike, name="E", mode="ebike", kwh_per_100=1.5, electricity_price=0.3)), "E")["breakdown"]["energy"] - 4800 / 100 * 1.5 * 0.3) < 0.01)
>     case("walk has no purchase cost", lambda: get(ev({"name": "Walk", "mode": "walk", "minutes_one_way": 120, "purchase_price": 999}), "Walk")["cash_year"] == 0)
>     case("time cost = hours x value", lambda: abs(get(ev(car), "Car")["time_cost_month"] - 20 * 2 * 240 / 60 * 20 / 12) < 0.01)
>     case("usable time share discounts transit time", lambda: abs(get(ev(dict(tr, usable_time_share=0.5)), "Transit")["time_cost_month"] - 40 * 2 * 240 / 60 * 20 * 0.5 / 12) < 0.01)
>     case("value-of-time override", lambda: get(ev(car, value_override=0), "Car")["time_cost_month"] == 0)
>     case("per trip = annual cash / trips", lambda: abs(get(ev(car), "Car")["cost_per_trip"] - 2016 / 480) < 0.001)
>     # mix: bike 60 % of days, transit 40 % -> transit 96 days: per ride 480 vs pass 960 -> per ride
>     mixo = {"name": "Mix", "mode": "mix", "shares": {"Bike": 0.6, "Transit": 0.4}}
>     case("mix: bike ownership full + transit pay-per-ride on its days", lambda: abs(get(ev(bike, tr, mixo), "Mix")["cash_year"] - (300 + 480)) < 0.01)
>     case("mix: time weighted by days", lambda: abs(get(ev(bike, tr, mixo), "Mix")["minutes_one_way"] - (0.6 * 35 + 0.4 * 40)) < 0.01)
>     multi = {"name": "P+R", "mode": "multi", "transfer_minutes": 5, "legs": [
>         {"mode": "car", "distance_one_way": 3, "minutes_one_way": 8, "fuel_l_per_100km": 8, "fuel_price": 1.5, "parking_per_day": 2},
>         {"mode": "transit", "distance_one_way": 7, "minutes_one_way": 20, "fare_per_ride": 2.5, "monthly_pass": 80}]}
>     case("multi: legs summed + transfer", lambda: (lambda r: abs(r["minutes_one_way"] - 33) < 0.01 and abs(r["cash_year"] - (1440 * 0.08 * 1.5 + 480 + 960)) < 0.01)(get(ev(multi), "P+R")))
>     case("break-even: car vs cheapest", lambda: (lambda res: (lambda b: abs(b["break_even_per_hour"] - (2016 - 300) / ((35 - 20) * 2 * 240 / 60)) < 0.01)(next(b for b in res["break_even"] if b["option"] == "Car")))(ev(car, bike)))
>     case("break-even uses lost hours (usable transit time)", lambda: next(b for b in ev(dict(tr, usable_time_share=0.75, subsidy_per_month=60), bike)["break_even"] if b["option"] == "Bike")["break_even_per_hour"] is None)
>     case("break-even: slower and dearer -> None", lambda: next(b for b in ev(car, tr, bike)["break_even"] if b["option"] == "Transit")["break_even_per_hour"] is None)
>     case("render has headline and table", lambda: "Cheapest in cash: **Bike**" in render(ev(car, tr, bike)) and "| Car |" in render(ev(car, tr, bike)))
>     case("render uses currency symbol", lambda: "€" in render(ev(car, sc={"currency": "EUR"})))
>     def bad(*opts, **sc):
>         try:
>             ev(*opts, sc=sc); return False
>         except InputError:
>             return True
>     case("mix shares must sum to 1", lambda: bad(bike, tr, dict(mixo, shares={"Bike": 0.6, "Transit": 0.6})))
>     case("mix share must name an option", lambda: bad(bike, dict(mixo, shares={"Bike": 0.5, "Train": 0.5})))
>     case("unknown mode rejected", lambda: bad({"name": "Boat", "mode": "boat", "minutes_one_way": 5}))
>     case("duplicate names rejected", lambda: bad(car, car))
>     case("missing fuel economy rejected", lambda: bad({"name": "Car", "mode": "car", "minutes_one_way": 20, "fuel_price": 1.5}))
>     case("negative price rejected", lambda: bad(dict(car, fuel_price=-1)))
>     case("bad units rejected", lambda: bad(car, units="furlongs"))
>     case("usable share above 1 rejected", lambda: bad(dict(tr, usable_time_share=1.5)))
>     passed = 0
>     for name, ok, err in cases:
>         passed += ok
>         print(("PASS " if ok else "FAIL ") + name + ("" if ok else f"  {err}"))
>     print(f"{passed}/{len(cases)} passed")
>     return 0 if passed == len(cases) else 1
> 
> 
> def main(argv=None):
>     ap = argparse.ArgumentParser(description="Compare commute options per month and year, including time value")
>     ap.add_argument("scenario", nargs="?")
>     ap.add_argument("--value-of-time", type=float, help="override value_of_time_per_hour")
>     ap.add_argument("--days-per-week", type=float, help="override days_per_week (e.g. 3 for hybrid work)")
>     ap.add_argument("--json", action="store_true")
>     ap.add_argument("--self-test", action="store_true")
>     a = ap.parse_args(argv)
>     if a.self_test:
>         return self_test()
>     if not a.scenario:
>         ap.error("give a scenario JSON file, or --self-test")
>     try:
>         with open(a.scenario, encoding="utf-8") as fh:
>             sc = json.load(fh)
>         if a.days_per_week is not None and not 0.5 <= a.days_per_week <= 7:
>             raise InputError("--days-per-week must be 0.5..7")
>         res = evaluate(sc, a.value_of_time, a.days_per_week)
>     except json.JSONDecodeError as e:
>         print(f"error: scenario is not valid JSON: {e}", file=sys.stderr)
>         return 2
>     except (OSError, InputError, UnicodeDecodeError) as e:
>         print(f"error: {e}", file=sys.stderr)
>         return 2
>     print(json.dumps(res, indent=2) if a.json else render(res), end="" if not a.json else "\n")
>     return 0
> 
> 
> if __name__ == "__main__":
>     sys.exit(main())

---
[← Back to Coding & Development](README.md) · [Main index](../../README.md)