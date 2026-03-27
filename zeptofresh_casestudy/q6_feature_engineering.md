# Q6 - Feature Engineering

proposing 3 new features that could help the late delivery prediction model. tried to think about what actually causes late deliveries rather than just combining columns randomly.

---

**Feature 1**

```
prep_to_distance_ratio = prep_time_mins / (rider_distance_km + 0.1)
```

what it captures: this compares how long the kitchen took to prepare vs how far the rider needs to travel. if prep_time is high but distance is short, the delay is happening in the kitchen not on the road. if prep_time is low but distance is high, the delay is a logistics problem. the two situations need different solutions.

why it helps: delivery_time_mins and prep_time_mins exist separately but their relationship to each other matters more than either alone. a 10 min prep for a 0.5km delivery is very different from a 10 min prep for a 5km delivery. this ratio captures that difference.

added 0.1 to denominator to avoid division by zero for any weird 0km distance entries.

---

**Feature 2**

```
order_complexity = items_count * (order_value_Rs / 500)
```

what it captures: a rough measure of how hard the order is to fulfil. more items means more picking and packing time. higher value means more expensive or varied items which probably take more care to pack. dividing order_value by 500 just scales it so the two parts are roughly comparable.

why it helps: a 2-item order worth Rs. 80 is easy to pack quickly. a 15-item order worth Rs. 2000 with fresh food, medicines and bakery items mixed is a nightmare. items_count alone misses the value dimension and order_value alone misses the complexity of having many separate items.

---

**Feature 3**

```
rush_hour_rain = is_weekend * rain_flag * (1 if order_hour in [8,9,12,13,19,20,21] else 0)
```

what it captures: flags orders that happen during peak hours on rainy weekends. this is the worst case scenario for late deliveries - high order volume, slow riders, and bad weather all at once.

why it helps: rain_flag, is_weekend and order_hour all exist as separate features. but the model might not automatically learn that their combination is especially dangerous. by creating this interaction feature we are explicitly telling the model "hey, these three things together are particularly bad". it should improve the model's ability to flag high-risk orders during these specific windows.

the order_hour check covers morning rush (8-9am), lunch (12-1pm) and dinner (7-9pm).
