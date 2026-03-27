# Q3 - Correlation Interpretation

**given: r = +0.74 between delivery_time_mins and refund_issued**

the product manager said: *"late deliveries cause refunds. so solving delay will eliminate refunds."*

---

**what is wrong with this conclusion**

the PM is making a classic mistake of treating correlation as causation. just because two things are related does not mean one is causing the other.

r = 0.74 tells us that when delivery time goes up, refunds also tend to go up. that is all it says. it does not say late delivery is the reason behind every refund.

also the word "eliminate" is too strong. even if ZeptoFresh somehow fixed all delays, customers would still raise refunds for other reasons like wrong items, damaged packaging, items out of stock etc. solving delay reduces some refunds but definitely does not eliminate them.

---

**what correlation actually tells us**

correlation measures the strength and direction of a linear relationship between two variables. r = +0.74 means strong positive relationship - they tend to move together. but the relationship could exist because:
- A causes B
- B causes A  
- some third variable C is causing both A and B
- it could even be a coincidence in rare cases

we need more investigation (like controlled experiments or causal analysis) to say anything about causation.

---

**two possible confounders**

1. **rain_flag** - on rainy days riders are slower so deliveries take longer. but rainy days also make customers more frustrated in general, they might be more likely to complain and request refunds regardless of how late the delivery actually was. so rain is independently causing both longer deliveries and more refunds. if you fixed delays on rainy days the refunds might still not go down much.

2. **order_category = Medicines** - medicine orders are time-critical. if medicines are even slightly late the customer is much more likely to demand a refund compared to a bakery item being 5 mins late. medicine orders might also naturally take longer due to prescription verification or cold chain handling. so the category is driving both the delay and the higher refund probability at the same time.
