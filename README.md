Algorithm (Prefix & Suffix Product)
The algorithm calculates the final product by splitting it into two parts: the product of all elements to the left (Prefix) and the product of all elements to the right (Suffix).
Initialize: Create an output array res of the same length as nums.
Prefix Pass:Set res[0] = 1.Iterate from i = 1 to n-1, setting res[i] = res[i-1] * nums[i-1].
Each index now holds the product of all elements to its left.Suffix Pass:Use a variable suffix initialized to 1.
Iterate backward from i = n-1 down to 0.Multiply res[i] by the current suffix.Update suffix by multiplying it with nums[i].
Result: The res array now contains the total product except for the element at each index.
