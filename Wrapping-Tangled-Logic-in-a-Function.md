Consider the following code.

```python
a, b = None, None
try:
  a = compute_a()  # this can raise an exception
  b = compute_b()  # this can raise an exception
except Exception as ex:
  if a:
    raise ex
```
In this example, compute_a and compute_b are just names for pieces of code which must be executed sequentially. For compute_b, There is no argument dependency on the results of compute_a, but just note that they should be treated as one unit of code (as a specific example, suppose compute_a validates an object and compute_b writes it to the DB).

Also, note that these functions currently take no parameters, this is done for simplicity for this example.

We want to write a function compute_a_and_b, which does the work of computing a and b. We may want this for 2 reasons.

- Suppose instead of computing a and b, we wanted to compute a to e, which represents an abstraction we can extract out of the function to shorten the code.
- We want to make sure whenever we compute_b, compute_a gets called beforehand. For example, maybe instead of compute_a and compute_b, we have validate_object and write_to_db, as mentioned above.

However, the following is not equivalent to the first piece of code. That is because compute_b could throw an exception before a and b are assigned.

```python
a, b = None, None
try:
  a, b = compute_a_and_b()
except Exception as ex:
  if a:
    raise ex
```

Proposed Solution 1: EasyDict of Mutable Variables to Simulate Passing by Reference in C++.

```python
def compute_a_and_b(mutable_variables):
  mutable_variables.a = compute_a()
  mutable_variables.b = compute_b()

mutable_variables = EasyDict(a=None, b=None)
try:
  compute_a_and_b(mutable_variables)
except Exception as ex:
  if mutable_variables.a:
    raise ex
```

One problem with this solution:

- We have no way of enforcing that compute_a_and_b should only modify the a and b attributes and not create new ones. 

We can instead create a custom class called FixedKeysEasyDict, which throws an error if you try to access/set an attribute not defined using the constructor. However, we have the problem that a programmer reading the code will wonder what a FixedKeysEasyDict is and why it needs to exist.

Proposed Solution 2: Dataclass Result

```python
@dataclass
class AAndBResult:
  a = None
  b = None
  exception = None

def compute_a_and_b():
  result = AAndBResult()
  try:
    result.a = compute_a()
    result.b = compute_b()
  except Exception as ex:
    result.exception = ex
  return result

result = None
try:
  result = compute_a_and_b()
  if result.exception:
    raise result.exception
except Exception as ex:
  if result.a:
    raise ex
```

Problems with this solution:

- returns an exception only to re-raise it

### Compute-A-to-D Variation of the Problem

Suppose we want to compute a to d, but instead of having 1 function called compute_a_to_d, we have compute_a_to_c, as well as compute_d. We may do this because compute_a_to_c represents a particular abstraction, and we want the ability to optionally add debug statements in between compute_a_to_c and compute_d. If we maintain 2 functions using either of the approaches mentioned above, we are left with the following problem.

- There is no way to enforce that compute_a_to_c must be computed before compute_d.

The final solution solves all of these problems in a unified way. I invite you to think about it before looking at the solution.

Final Solution: Create a class called AAndBComputeManager

````python

class AAndBComputeManager:
  _a = None
  _b = None

  def compute_a_and_b(self):
    self._a = compute_a()
    self._b = compute_b()

  @property
  def a(self):
    return self._a

  @property
  def b(self):
    return self._b

compute_manager = AAndBComputeManager()
try:
  compute_manager.compute_a_and_b()
except Exception as ex:
  if compute_manager.a:
    raise ex

```

Advantages of this approach

- manages workflow and partial results within a single class and its method
- flexible (e.g. can adapt to the compute-A-to-D variation of the problem)

One disadvantage of this approach is the name AAndBComputeManager, though for a more specific use case, this can be improved. For example, if our code is purchasing items and logging this to the DB, we can call the class ItemPurchaser.

To address the compute-A-to-D variation of the problem, we can do the following.

```python

class AToDComputeStage(Enum):
  A_TO_C = 'a_to_c'
  D = 'd'
  DONE = 'done'

class AToDComputeManager:
  _a = None
  _b = None
  _c = None
  _d = None
  _current_stage = AToDComputeStage.A_TO_C.value

  def _validate_current_stage(self, expected_stage):
    if self._current_stage == AToDComputeStage.DONE.value:
      raise ValueError('The object has completed its computation. Create another object to perform actions again.)
    if self._current_stage != expected_stage:
      raise ValueError('compute_a_to_c and compute_d must be called together and sequentially in that order.')

  def compute_a_to_c(self):
    self._validate_current_stage(AToDComputeStage.A_TO_C.value)
    self._a = compute_a()
    self._b = compute_b()
    self._c = compute_c()
    self._current_stage = AToDComputeStage.D.value

  def compute_d(self):
    self._validate_current_stage(AToDComputeStage.D.value)
    self._d = compute_d()
    self._current_stage = AToDComputeStage.DONE.value

  @property
  def a(self):
    return self._a

  @property
  def b(self):
    return self._b

  @property
  def c(self):
    return self._c

  @property
  def d(self):
    return self._d

compute_manager = AToDComputeManager()
try:
  compute_manager.compute_a_to_c()
  logger.info(...)
  compute_manager.compute_d()
except Exception as ex:
  if compute_manager.a:
    raise ex
```