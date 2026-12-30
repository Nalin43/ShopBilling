\# Debug Notes - Shop Billing App



\## Bug 1 - NullReferenceException



Root Cause:

The ToUpper() method was called on a null coupon.



Before:

coupon.ToUpper()



After:

coupon?.ToUpper()



Fix:

Used the null-conditional operator to prevent

NullReferenceException.



\## Bug 2 - Incorrect Subtotal



Root Cause:

The loop started at index 1, skipping the first item.



Before:

for (int i = 1; i < items.Count; i++)



After:

for (int i = 0; i < items.Count; i++)



Fix:

Changed the starting index from 1 to 0.



\## Bug 3 - Incorrect Discount Condition



Root Cause:

The condition excluded a subtotal of exactly 1000.



Before:

subtotal > 1000



After:

subtotal >= 1000



Fix:

Changed the condition to include 1000.



\## Bug 4 - Integer Division



Root Cause:

Integer division of 10 / 100 returned 0.



Before:

return subtotal \* (10 / 100);



After:

return subtotal \* 10 / 100;



Fix:

Performed decimal multiplication before division.



\## Bug 5 - Incorrect GST Calculation



Root Cause:

GST was calculated on the original subtotal.



Before:

decimal gst = subtotal \* 0.18m;



After:

decimal gst = (subtotal - discount) \* 0.18m;



Fix:

Calculated GST after applying the discount.



\## Debugging Tools



\- Visual Studio Debugger

\- Breakpoints

\- Watch Window

\- GitHub Copilot



\## Watch Expressions



\- coupon

\- subtotal

\- i

\- items.Count

\- discount

\- 10 / 100

\- subtotal - discount



\## GitHub Copilot Explanation



GitHub Copilot explained that calling ToUpper()

on a null coupon causes NullReferenceException.



The coupon variable is declared as string?,

which means it can contain a null value.



Copilot suggested using coupon?.ToUpper()

to safely handle null values.



It also suggested traditional null checking

and string.IsNullOrEmpty() as alternatives.



The null-conditional operator was selected

because it is simple and concise.



\## Final Expected Output



Bill 1: 1600.00 | 0.00 | 1888.00

Bill 2: 1000.00 | 100.00 | 1062.00

Bill 3: 50.00 | 0.00 | 59.00



\## Conclusion



The five bug fixes address null handling,

loop indexing, discount eligibility,

integer division and GST calculation.



