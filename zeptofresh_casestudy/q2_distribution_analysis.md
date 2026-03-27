# Q2 - Distribution Analysis

**given: mean = 18.4, median = 14.2**

---

**what does mean > median tell us**

when the mean is higher than the median it means the distribution is right skewed. most deliveries are happening quickly (somewhere around 12-14 mins based on the median) but there are a bunch of very late deliveries like 60, 90 even 142 mins that are dragging the mean upward. the tail is on the right side.

basically the typical customer gets their order in around 14 mins but the average looks higher than that because of the really bad outlier deliveries.

---

**rough ASCII histogram**

```
freq
 |
 |   ##
 |  ####
 | ######
 | ########
 | ##########  #
 | ############    #
 | ###############        #      #
 +-----------------------------------------> mins
   5  10  15  20  25  30  40   60   90  142
```

most of the orders sit between 10-20 mins, then the frequency drops off but there is a long tail stretching to the right all the way to 142 mins

---

**what transformation to apply before modeling**

i would use log transformation

reason: the log function compresses large values more than small values. so a delivery time of 142 mins becomes log(142) ≈ 4.95 and a delivery time of 14 mins becomes log(14) ≈ 2.64. the gap between them is much smaller after transformation which helps the model not overreact to extreme values.

also a lot of ML models work better when features are roughly symmetric. log transform pulls the right tail in and makes the distribution closer to normal.

how to do it:
```
import numpy as np
df['log_delivery_time'] = np.log1p(df['delivery_time_mins'])
```

using log1p because it handles edge cases better than plain log (log1p(x) = log(1+x))

after this i would plot a histogram of log_delivery_time to check if it looks more symmetric
