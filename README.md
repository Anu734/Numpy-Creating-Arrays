# Numpy-Creating-Arrays
Create a NumPy ndarray Object
NumPy is used to work with arrays. The array object in NumPy is called ndarray.
We can create a NumPy ndarray object by using the array() function.
In NumPy, you can create arrays in several ways, depending on whether you want to:
Create them from existing data (lists, tuples, other arrays)
Create them with initial values (zeros, ones, random numbers, sequences)
Create them with specific patterns (ranges, evenly spaced numbers, identity matrices, etc.)
## Example:-
import numpy as np
arr = np.array([1, 2, 3, 4, 5])
print(arr)
print(type(arr))
# All zeros
zeros_arr = np.zeros((3, 4))   # 3 rows, 4 columns
print(zeros_arr)

# All ones
ones_arr = np.ones((2, 3))
print(ones_arr)

# Uninitialized values (faster, but values are random garbage)
empty_arr = np.empty((2, 3))
print(empty_arr)

# Filled with a specific number
full_arr = np.full((3, 3), 7)
print(full_arr)

✅ Tips:

Always import numpy as np at the start.
Use .shape to check dimensions.
NumPy arrays are faster and more memory-efficient than Python lists for large datasets.
