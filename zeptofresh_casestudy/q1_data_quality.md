# Q1 - Data Quality Issues

went through all 6 observations and picked out 4 problems that stood out to me

---

**Problem 1 - delivery_time_mins = 0 for 214 rows**

this is a data entry error. a delivery cannot take 0 minutes physically, the rider still has to travel some distance. my guess is these rows were auto-marked as delivered the moment the order was placed, probably a system bug.

what i would do: just drop these rows before any analysis
```
df = df[df['delivery_time_mins'] > 0]
```
214 out of 110,000 is less than 0.2% so removing them wont hurt the dataset much

---

**Problem 2 - order_value_Rs going up to Rs. 2,95,000 for a bakery item**

this is an outlier. the median is Rs. 310 and mean is Rs. 620. a bakery order worth nearly 3 lakh is clearly not a normal order, probably a bulk catering order or a data entry mistake where someone typed an extra zero.

what i would do: use the IQR method to find the upper fence and cap anything above it
```
Q1 = df['order_value_Rs'].quantile(0.25)
Q3 = df['order_value_Rs'].quantile(0.75)
IQR = Q3 - Q1
upper = Q3 + 1.5 * IQR
df = df[df['order_value_Rs'] <= upper]
```

---

**Problem 3 - prep_time_mins has negative values (min = -6)**

this is a structural issue / data entry error. preparation time cannot be negative. this probably happened because the timestamp when prep ended was recorded before the timestamp when prep started, which means the timestamps themselves were wrong.

what i would do: replace negatives with 0 since we cant know the real value
```
df['prep_time_mins'] = df['prep_time_mins'].apply(lambda x: max(x, 0))
```

---

**Problem 4 - customer_rating has 9800 nulls and some 0 values**

two issues in one column. 9800 missing values is around 9% of the dataset which is significant. on top of that some ratings are 0 which is outside the valid 1-5 range so those are also wrong.

what i would do: 
- first replace 0 with NaN so both problems are treated the same way
- then fill NaN with the median rating grouped by order_category since different categories probably have different average ratings
```
df['customer_rating'] = df['customer_rating'].replace(0, float('nan'))
df['customer_rating'] = df.groupby('order_category')['customer_rating'].transform(lambda x: x.fillna(x.median()))
```
