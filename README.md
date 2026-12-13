# Student Name: TARUN K

**Registration Number:** 212226040562

## 1. NumPy: Column-wise Sorting of a 2D Array

### 🎯 Aim
To sort each column of a two-dimensional NumPy array in ascending order.

### 🧠 Algorithm
1. Import NumPy and define a 2D array.
2. Sort along axis `0`, which sorts each column independently.
3. Display the original array and the sorted array.

### 💻 Program
```python
import numpy as np

array = np.array([[3, 9, 2],
                  [1, 5, 8],
                  [6, 4, 7]])
sorted_array = np.sort(array, axis=0)

print("Original array:")
print(array)
print("Column-wise sorted array:")
print(sorted_array)
```

### Output
```text
Original array:
[[3 9 2]
 [1 5 8]
 [6 4 7]]
Column-wise sorted array:
[[1 4 2]
 [3 5 7]
 [6 9 8]]
```

### Result
The program sorts every column of the 2D array in ascending order.

## 2. NumPy: Find Indices Where x Is Greater Than or Equal to y

### 🎯 Aim
To find the indices where each element of array `x` is greater than or equal to its corresponding element in array `y`.

### 🧠 Algorithm
1. Import NumPy and define equal-length arrays `x` and `y`.
2. Compare the arrays element by element using `x >= y`.
3. Use `np.where()` to obtain the matching indices.
4. Display the indices.

### 💻 Program
```python
import numpy as np

x = np.array([1, 4, 3, 7])
y = np.array([2, 4, 5, 6])
indices = np.where(x >= y)[0]

print(indices)
```

### Output
```text
[1 3]
```

### Result
The program reports indices 1 and 3, where `x` is equal to or greater than `y`.

## 3. NumPy: Replace the Second Column in a 2D Array

### 🎯 Aim
To delete the second column of a 2D array and insert a replacement column at the same position.

### 🧠 Algorithm
1. Import NumPy and define the 2D array and replacement column.
2. Delete column index `1` using `np.delete()`.
3. Insert the replacement column at index `1` using `np.insert()`.
4. Display the original and updated arrays.

### 💻 Program
```python
import numpy as np

array = np.array([[1, 2, 3],
                  [4, 5, 6],
                  [7, 8, 9]])
new_column = np.array([[20], [50], [80]])
without_second_column = np.delete(array, 1, axis=1)
updated_array = np.insert(without_second_column, 1, new_column, axis=1)

print("Original array:")
print(array)
print("Updated array:")
print(updated_array)
```

### Output
```text
Original array:
[[1 2 3]
 [4 5 6]
 [7 8 9]]
Updated array:
[[ 1 20  3]
 [ 4 50  6]
 [ 7 80  9]]
```

### Result
The program replaces the original second column with the supplied values.

## 4. Pandas: DataFrame with Custom Index Labels

### 🎯 Aim
To create and display a Pandas DataFrame from a dictionary and assign custom row index labels.

### 🧠 Algorithm
1. Import Pandas and define the `exam_data` dictionary.
2. Define a list of custom index labels.
3. Pass the dictionary and labels to `pd.DataFrame()`.
4. Display the DataFrame.

### 💻 Program
```python
import pandas as pd

exam_data = {
    'name': ['Anastasia', 'Dima', 'Katherine'],
    'score': [12.5, 9, 16.5],
    'attempts': [1, 3, 2],
    'qualify': ['yes', 'no', 'yes']
}
labels = ['a', 'b', 'c']
dataframe = pd.DataFrame(exam_data, index=labels)
print(dataframe.to_string())
```

### Output
```text
       name  score  attempts qualify
a  Anastasia   12.5         1     yes
b       Dima    9.0         3      no
c  Katherine   16.5         2     yes
```

### Result
The program creates and displays the DataFrame with the specified custom index labels.

## 5. Pandas: Join Two DataFrames Along Rows

### 🎯 Aim
To concatenate two Pandas DataFrames row-wise into a new DataFrame.

### 🧠 Algorithm
1. Import Pandas and create the first DataFrame.
2. Create a second DataFrame with the same columns.
3. Concatenate them along `axis=0`, resetting the row index.
4. Display the combined DataFrame.

### 💻 Program
```python
import pandas as pd

student_data1 = pd.DataFrame({
    'Name': ['Alice', 'Bob'],
    'Age': [20, 21]
})
student_data2 = pd.DataFrame({
    'Name': ['Charlie', 'David'],
    'Age': [22, 23]
})
combined = pd.concat([student_data1, student_data2], axis=0, ignore_index=True)
print(combined.to_string())
```

### Output
```text
      Name  Age
0    Alice   20
1      Bob   21
2  Charlie   22
3    David   23
```

### Result
The program concatenates both DataFrames row-wise and displays all four rows.