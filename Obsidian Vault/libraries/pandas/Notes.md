
## Series
- **1-dimensional labeled array** holding any data type, like a column on a spreadsheet

1. **series() constructor:**
	- the** `series()` function is a *constructor* that **stores your data into a column**, labeling each value to an **index** starting at 0 
		- also returns **metadata** describing type of data being stored 
			```
			imagine you have array data = [100, 102, 104]
			turn it into a sereies by: 
				series = pd.Series(data)
				
				print(series)
			
			```

2. **changing the index values:**
	- to **change the index** that each value is saved to, modify the **second argument** :
	```
	data = [100, 102, 104]
		series = pd.Series(data, index=["a", "b", "c"])
			
		print(series)
			
		a.  100
		b.  102
		c.  104
	```

3. **accessing data**
	- `loc.[]` , or *location*, returns the **value** at a given index 
	```
	print(series.loc["a"])
	
	100
	```
	- it also allows you to **modify** a value at a given index 
	```
	series.loc["c"] = 200 
	
	print(series)
	
	100, 102, 200
	```
	- to locate by **integer position**, use `iloc[]` (*index location*)
		- **it doesn't matter what each index is named**, as it will always begin from 0
	```
	print(series.iloc[1])
	
	104
	```

3. **filtering by value** 
	-   using the *subscript operator* [] , you can filter **within the series itself** 
	`print(series[series >= 200])` filters for values **greater than or equal to 200**

4. **using dictionaries**
	create a dictionary:
		`calories = {"Day 1": 1750, "Day 2": 2000, "Day 3": 1700}`
	the **Series()** constructor will use the keys as **index values** 
		`series = pd.Series(calories)`
	filtering for a value will **return the key and the value that was filtered:**
		`print(series[series >= 2000])`
		`Day 2.  2000`

## DataFrames


