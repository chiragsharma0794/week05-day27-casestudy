# Q4 - Bimodal Pattern in Mumbai and Bangalore

**observation: two peaks in tier-1 cities**
- peak 1: 12-14 mins
- peak 2: 28-32 mins

smaller cities show only one peak

---

**operational reasons for the two peaks**

honestly when i first read this i thought it was just noise but it actually makes sense when you think about how these cities work.

**reason 1 - traffic during peak hours**

Mumbai and Bangalore have very unpredictable traffic. the same route that takes 8 mins at 11am can take 25 mins at 6pm. so the same hub is producing two completely different delivery times depending on when the order comes in. off-peak orders cluster at 12-14 mins, peak hour orders cluster at 28-32 mins. smaller cities dont have this traffic problem so all deliveries fall in a similar range.

**reason 2 - mix of nearby and far customers**

in metro cities the delivery radius of a hub covers both customers who are 1km away and customers who are 4-5km away. orders going to close customers finish in 12-14 mins while orders going to the edge of the zone take 28-32 mins. in smaller cities the hubs cover smaller areas so customer distances are more similar.

**reason 3 - hub performance variation**

some hubs in Mumbai might be very efficient (fast prep, experienced riders) and some might be struggling. the two peaks could actually represent two groups of hubs rather than two groups of customers.

---

**why this must be addressed before modeling**

a prediction model assumes the data it is trained on follows some consistent pattern. if the data has two separate groups mixed together, the model will try to find one average pattern that doesnt actually describe either group well.

imagine trying to draw one straight line through two separate clusters of points - the line will miss both clusters.

---

**what modeling mistake could happen if ignored**

the model will predict around 20-22 mins for most orders which is the middle ground between the two peaks. but in reality almost no orders actually finish in 20-22 mins - they either finish in 12-14 or 28-32. so the model will be consistently wrong for almost every prediction.

it might also pick up wrong feature relationships. for example it might learn that a certain hub_id or city is "risky" when really the issue is just time of day. this makes the model less useful and harder to interpret.

the fix would be to either build separate models for metro and non-metro cities, or add order_hour and hub_id as features so the model can figure out which peak an order belongs to.
