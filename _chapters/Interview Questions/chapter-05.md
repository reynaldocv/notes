---
layout: home
chapter: "Vision AI"
course: "Interview Questions"
permalink: "interview-05/"
---

# Interview Question 

## Question 01: Partial Function

Implement a function called partial that takes:

A function as its first argument (func)

An arbitrary number of positional and keyword arguments

The function should return a new function representing the partial application of the provided arguments to func. The returned function should take any remaining arguments and return the value that func would return if provided with all the previous and current arguments.

Note: Arguments provided to the partial function are not passed again on further calls to the returned function.

```python

def compute(*args, **kwargs):
    if kwargs["operation"] == "add":
        return sum(args)
    elif kwargs["operation"] == "max":
        return max(args)
    elif kwargs["operation"] == "min":
        return min(args)
    else:
        return -1

result = partial(compute, operation="min")
result = partial(result, 4, 8, 5)
result = partial(result, 1)

print(result(2))  # Should print 1

```

The result is 1, which is the minimum value after all arguments are provided as though called at once: compute(4, 8, 5, 1, 2, operation="min").

Function Description
Complete the function partial in the editor with the following parameters:
- func: A function
- *args: Arguments
- **kwargs: Keyword Arguments

**Returns**
The function should return a partial application of the func given as input.

**Solution**

```python
def partial(func, *args, **kwargs):
    def wrapper(*more_args, **more_kwargs):
        merged_kwargs = {**kwargs, **more_kwargs}
        
        return func(*args, *more_args, **merged_kwargs)

    return wrapper

The function partial takes a function func and an arbitrary number of positional and keyword arguments. It returns a new function wrapper that takes any remaining arguments and merges them with the previously provided arguments. When the wrapper is called, it invokes func with all the accumulated arguments and keyword arguments, effectively allowing for partial application of the original function.

In **result = partial(compute, operation="min")**, we are creating a new function wrapper that calls compute with the keyword argument operation set to "min". And, it saved as result. 

In **result = partial(result, 4, 8, 5)**, we are creating another partial function by calling the previously created partial function with additional positional arguments.

In **result = partial(result, 1)**, we are creating yet another partial function by calling the previously created partial function with an additional positional argument.

Finally, when we call **result(2)**, it invokes the compute function with all the accumulated arguments: 4, 8, 5, 1, 2 and the keyword argument operation="min". The compute function then returns the minimum value among these arguments, which is 1. 


## Question 02: Color Extraction and Alpha Blending

The requirement is to make the input image (excluding the background) fully transparent, as shown in the figure, using OpenCV. The background color is represented as (0, 0, 0) in RGB form.

Note: The image has been read by OpenCV imread() function as img.

(Figure shows an input graphic on the left—dots, a triangle, a vertical bar, dots, and another triangle on a dark background—transformed on the right into the same shapes against a checkered transparency pattern.)

Which of the following code snippets achieves this functionality? Select all that apply.

```python 
img = img[:,:,::-1] 
r = img[:,:,0] ; 
g = img[:,:,1] ; 
b = img[:,:,2] 
a = np.logical_or(r>0, g>0) ; 
a = np.logical_or(a, b>0) ; 
alpha = (np.ones(a.shape)*255 ; alpha[a] = 0 img = np.concatenate((img, np.expand_dims(alpha, 2)), 2)); 
```



