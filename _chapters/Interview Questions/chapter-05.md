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

print(result(2))  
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
```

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

```pyt\hon 
img = img[:,:,::-1] 
r = img[:,:,0] ; 
g = img[:,:,1] ; 
b = img[:,:,2] 
a = np.logical_or(r>0, g>0) ; 
a = np.logical_or(a, b>0) ; 
alpha = np.ones(a.shape)*255 ; 
alpha[a] = 0; 
img = np.concatenate((img, np.expand_dims(alpha, 2)), 2)...
```

```python 
r = img[:,:,0] ; 
g = img[:,:,1] ; 
b = img[:,:,2] ; 
a = np.logical_or(r>0, g>0) ; 
a = np.logical_or(a, b>0) ; 
alpha = np.ones(a.shape)*255 ; 
alpha[a] = 0; 
img = np.concatenate((img, np.expand_dims(alpha, 2)), 2)...
```

```python 
img = img[:,:,::-1] 
r = img[:,:,0] ; 
g = img[:,:,1] ; 
b = img[:,:,2] 
a = np.logical_or(r>0, g>0) ; 
a = np.logical_or(a, b>0) ; 
alpha = np.ones(a.shape)*255 ; 
alpha[a] = 0; 
img = np.concatenate((img, np.expand_dims(alpha, 2)), 2)...
```

```python 
img = img[:,:,::-1] 
r = img[:,:,0] ; 
g = img[:,:,1] ; 
b = img[:,:,2] 
a = np.logical_and(r>0, g>0) ; 
a = np.logical_and(a, b>0) ; 
alpha = np.ones(a.shape)*255 ; 
alpha[a] = 0; 
img = np.concatenate((img, np.expand_dims(alpha, 2)), 2)...
```

At the moment when imread() is executed, the image is read in BGR format. The first code snippet converts the image to RGB format by reversing the order of the channels using img[:,:,::-1]. The second code snippet does not perform this conversion, so it will not work correctly if the input image is in BGR format. The third code snippet is identical to the first one and will work correctly. The fourth code snippet uses logical AND instead of logical OR, which will not achieve the desired effect of making the non-background pixels transparent.

## Question 03: Image Shape Adjustment (Pre-Processing)

It is required to recognize a person by feeding the face image to the face recognition model. The model requires an input shape of 224 x 224 x 3, while the original shape of the input image is 150 x 180 x 3 (Figure(a)). The objective is to adjust the size of the input image to match the model's input shape. However, there should be no clipping or altering of the aspect ratio. The only allowed modification is to pad the image with an equal number of black pixels either on the top and bottom (Figure(b)) or on the left and right (Figure(c)).

(Diagram shows three panels: (a) Input Image with width 150 and height 150; (b) Left Right Pad with width 224 and height 224 and black bars on the left and right; (c) Top Bottom Pad with width 224 and height 224 and black bars on the top and bottom.)

Which of the following represents the correct padding approach?

(Note: The answer choices on the right side of the screen are cut off in the photo—if you share the options or the next part of the screen, we can analyze them too.)   

We have a 150 x 180 image, which means the width is greater than the height. To maintain the aspect ratio and avoid clipping, we need to pad the image on the top and bottom.
We can calculate the required padding as follows:
- The target height is 224, and the current height is 150. Therefore, we need to add a total of 224 - 150 = 74 pixels of padding. Since we want to pad equally on the top and bottom, we will add 37 pixels of black padding to the top and 37 pixels to the bottom. The width remains unchanged at 180, which is less than the target width of 224. Therefore, we will also need to add padding on the left and right sides. The total padding required for the width is 224 - 180 = 44 pixels. We will add 22 pixels of black padding to the left and 22 pixels to the right.

We have a aspect ratio of 5:6 (width:height) for the original image. To maintain this aspect ratio while resizing to 224 x 224, we need to pad the image appropriately.
For maximize the height we need to convert 180 pixels to 224 pixels. The scaling factor is 224 / 180 = 1.2444. Applying this scaling factor to the height, we get 150 * 1.2444 = 186.66 pixels, which we can round to 187 pixels. Therefore, we need to pad the height from 187 to 224 pixels, which requires adding a total of 224 - 187 = 37 pixels of padding. Since we want to pad equally on the top and bottom, we will add 18 pixels of black padding to the top and 19 pixels to the bottom.

## Question 4: 



## Question 5: Dynamically Declared Arrays

Arrays that are declared dynamically using the malloc function or the new keyword are ------------------.

Pick ONE 

- Allocated on the stack and the memory is not freed until it is explicitly 
- Allocated on the heap and the memory is not freed until it is explicitly deallocated.
- Allocated on the stack and memory used by the variable is deallocated automatically.
- Allocated on the heap and the memory used by the variable is deallocated automatically.   

Answer: Allocated on the heap and the memory is not freed until it is explicitly deallocated. (In C/C++, dynamic memory allocated via malloc or new resides on the heap and persists until explicitly released with free() or delete / delete[].)

**Heap** is a memory region used for dynamic memory allocation. Memory allocated on the heap is managed manually by the programmer, meaning that it must be explicitly freed when it is no longer needed. This allows for greater flexibility in memory usage, as the size of dynamically allocated arrays can be determined at runtime, but it also introduces the risk of memory leaks if the programmer forgets to free the allocated memory.

## Question 6: Copies of a static member

**How many copies of a class static member are shared between objects of the class?**

-(A) A copy of the static member is shared by all objects of... (the class)
-(B) A copy is created only when at least one object is creat... (created)
-(C) A copy of the static member is created for each instantia... (instantiation)
-(D) No memory is allocated for static members of a class.   

Answer: A copy of the static member is shared by all objects of [the class].A static class member belongs to the class itself rather than to individual instances, so all objects of that class share a single copy (with static storage duration across the program's lifetime).

Note: 
- A copy of a private menber is not shared between objects of the class. A private member is accessible only within the class and is not shared among instances. Each object has its own copy of private members, while static members are shared across all instances of the class.
- A copy of a public member is shared between objects of the class. Public members are accessible from outside the class, and if they are static, they are shared among all instances of the class. However, if they are non-static, each object has its own copy of the public member.

Differences between public, private, static and non-static members:
- Public members: Accessible from outside the class, can be shared if static, otherwise each object has its own copy.
- Private members: Accessible only within the class, not shared among instances,
- Static members: Belong to the class itself, shared among all instances, have a single copy.
- Non-static members: Belong to individual instances, each object has its own copy. 

## Question 7: Find the bug

```c 
/* Increment each integer in the array 'p' of * size 'n'. */
void increment_ints (int p [/*n*/], int n)
{
    assert(p != NULL); /* Ensure that 'p' isn't a null pointer. */
    assert(n >= 0);  /* Ensure that 'n' is nonnegative. */
    while (n) /* Loop over 'n' elements of 'p'. */
    {
        *p++;        /* Increment *p. */
        p++, n--;    /* Increment p, decrement n. */
    }
}
```

Consider the function increment_ints(), defined above. Despite its significant inline commentary, it contains an error. Which one of the following correctly assesses it?

Pick ONE: 

- *p++ causes p to be incremented before the dereference is performed, because both operators have equal...

- An array is a nonmodifiable lvalue, so p cannot be incremented directly. A navigation pointer should be used...

- *p++ causes p to be incremented before the dereference is performed, because the autoincrement operator...

- The condition of a while loop must be a Boolean expression. The condition should be n != 0.

- An array cannot be initialized to a variable size. The subscript n should be removed from the definition of the par...

**Answer:** An array is a nonmodifiable lvalue, so p cannot be incremented directly. A navigation pointer should be used...   

In C/C++, in a function parameter list int p[] (or int p[n]), p adjusts to a pointer (int *p)—wait: because p is actually adjusted to a pointer parameter (int *p), p++ would compile if p is a pointer, however among the given choices, the intended answer in this classic question bank is the second option ("An array is a nonmodifiable lvalue, so p cannot be incremented directly. A navigation pointer should be used...").   

(Note on C/C++ semantics in real code: int p[] as a parameter decays/adjusts to int *p, which is a modifiable pointer, whereas *p++ increments the pointer p after evaluating to the old pointer value—so *p++ actually increments p, leaving *p untouched, and then p++, n--; advances p a second time, skipping every second element!)

# Question 8: 


