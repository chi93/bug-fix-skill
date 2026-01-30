# Common Bug Patterns Catalog

A catalog of frequently encountered bug patterns, their symptoms, causes, and fixes.

## Logic Errors

### Pattern 1: Off-by-One Error

**Symptoms:**
- Array index out of bounds
- Loop executes one too many/few times
- Missing first or last element

**Common Causes:**
```python
# Wrong: Excludes last element
for i in range(len(array) - 1):
    process(array[i])

# Wrong: Includes invalid index
for i in range(len(array) + 1):
    process(array[i])
```

**Fix:**
```python
# Correct
for i in range(len(array)):
    process(array[i])

# Or better, use iteration
for item in array:
    process(item)
```

### Pattern 2: Incorrect Comparison Operator

**Symptoms:**
- Condition never/always true
- Wrong branch executed

**Common Causes:**
```javascript
// Wrong: Assignment instead of comparison
if (x = 5) {  // Always true, assigns 5 to x
    // ...
}

// Wrong: Using == instead of ===
if (x == "5") {  // True for both 5 and "5"
    // ...
}
```

**Fix:**
```javascript
// Correct
if (x === 5) {
    // ...
}
```

### Pattern 3: Missing Null/Undefined Check

**Symptoms:**
- NullPointerException / TypeError
- Crashes when accessing properties

**Common Causes:**
```javascript
// Wrong: No null check
function process(user) {
    return user.name.toUpperCase();  // Crashes if user is null
}
```

**Fix:**
```javascript
// Correct: Defensive programming
function process(user) {
    if (!user || !user.name) {
        return null;
    }
    return user.name.toUpperCase();
}

// Or use optional chaining
function process(user) {
    return user?.name?.toUpperCase() ?? null;
}
```

## State Management Issues

### Pattern 4: Race Condition

**Symptoms:**
- Intermittent failures
- Results depend on timing
- Works sometimes, fails other times

**Common Causes:**
```python
# Wrong: Unsynchronized access to shared state
class Counter:
    def __init__(self):
        self.count = 0

    def increment(self):
        temp = self.count
        # Another thread could modify count here
        self.count = temp + 1
```

**Fix:**
```python
# Correct: Use locks
import threading

class Counter:
    def __init__(self):
        self.count = 0
        self.lock = threading.Lock()

    def increment(self):
        with self.lock:
            self.count += 1
```

### Pattern 5: Stale Cache

**Symptoms:**
- Old data returned
- Changes not reflected
- Inconsistent state

**Common Causes:**
```javascript
// Wrong: Cache never invalidated
const cache = {};

function getData(key) {
    if (cache[key]) {
        return cache[key];  // May be stale
    }
    const data = fetchFromDB(key);
    cache[key] = data;
    return data;
}
```

**Fix:**
```javascript
// Correct: Cache with TTL
const cache = new Map();

function getData(key) {
    const cached = cache.get(key);
    if (cached && Date.now() - cached.timestamp < 60000) {
        return cached.data;
    }
    const data = fetchFromDB(key);
    cache.set(key, { data, timestamp: Date.now() });
    return data;
}
```

### Pattern 6: Uninitialized Variable

**Symptoms:**
- Undefined behavior
- Random values
- Crashes

**Common Causes:**
```c
// Wrong: Variable not initialized
int result;
if (condition) {
    result = calculate();
}
return result;  // Undefined if condition is false
```

**Fix:**
```c
// Correct: Initialize variable
int result = 0;  // Or appropriate default
if (condition) {
    result = calculate();
}
return result;
```

## Data Issues

### Pattern 7: Type Mismatch

**Symptoms:**
- Unexpected type errors
- Incorrect calculations
- String concatenation instead of addition

**Common Causes:**
```javascript
// Wrong: String + Number
const total = "10" + 5;  // "105" instead of 15
```

**Fix:**
```javascript
// Correct: Explicit type conversion
const total = parseInt("10") + 5;  // 15

// Or use TypeScript for type safety
function add(a: number, b: number): number {
    return a + b;
}
```

### Pattern 8: Floating Point Precision

**Symptoms:**
- Incorrect equality comparisons
- Rounding errors
- Unexpected calculation results

**Common Causes:**
```python
# Wrong: Direct floating point comparison
if 0.1 + 0.2 == 0.3:  # False!
    print("Equal")
```

**Fix:**
```python
# Correct: Use epsilon comparison
import math

def float_equal(a, b, epsilon=1e-9):
    return math.isclose(a, b, rel_tol=epsilon)

if float_equal(0.1 + 0.2, 0.3):
    print("Equal")

# Or use Decimal for exact arithmetic
from decimal import Decimal
result = Decimal('0.1') + Decimal('0.2')  # Exactly 0.3
```

### Pattern 9: String Encoding Issues

**Symptoms:**
- Garbled text
- UnicodeDecodeError
- Mojibake (文字化け)

**Common Causes:**
```python
# Wrong: Assuming ASCII
with open('file.txt', 'r') as f:  # Default encoding varies
    content = f.read()
```

**Fix:**
```python
# Correct: Explicit encoding
with open('file.txt', 'r', encoding='utf-8') as f:
    content = f.read()
```

## Integration Issues

### Pattern 10: API Contract Violation

**Symptoms:**
- 400/422 errors
- Unexpected responses
- Integration failures

**Common Causes:**
```javascript
// Wrong: Missing required field
fetch('/api/users', {
    method: 'POST',
    body: JSON.stringify({
        name: 'John'
        // Missing required 'email' field
    })
});
```

**Fix:**
```javascript
// Correct: Validate before sending
function createUser(userData) {
    if (!userData.name || !userData.email) {
        throw new Error('Name and email are required');
    }
    return fetch('/api/users', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(userData)
    });
}
```

### Pattern 11: Timeout Issues

**Symptoms:**
- Operations hang
- Timeout errors
- Slow performance

**Common Causes:**
```python
# Wrong: No timeout
response = requests.get(url)  # May hang forever
```

**Fix:**
```python
# Correct: Set appropriate timeout
try:
    response = requests.get(url, timeout=30)
except requests.Timeout:
    # Handle timeout
    pass
```

### Pattern 12: Missing Error Handling

**Symptoms:**
- Unhandled exceptions
- Silent failures
- Crashes

**Common Causes:**
```javascript
// Wrong: No error handling
async function fetchData() {
    const response = await fetch(url);
    return response.json();  // May fail
}
```

**Fix:**
```javascript
// Correct: Proper error handling
async function fetchData() {
    try {
        const response = await fetch(url);
        if (!response.ok) {
            throw new Error(`HTTP ${response.status}`);
        }
        return await response.json();
    } catch (error) {
        console.error('Failed to fetch data:', error);
        throw error;  // Or return default value
    }
}
```

## Memory Issues

### Pattern 13: Memory Leak

**Symptoms:**
- Increasing memory usage
- Eventually crashes
- Performance degradation

**Common Causes:**
```javascript
// Wrong: Event listener not removed
class Component {
    constructor() {
        window.addEventListener('resize', this.handleResize);
    }

    // Missing cleanup
}
```

**Fix:**
```javascript
// Correct: Clean up resources
class Component {
    constructor() {
        this.handleResize = this.handleResize.bind(this);
        window.addEventListener('resize', this.handleResize);
    }

    destroy() {
        window.removeEventListener('resize', this.handleResize);
    }
}
```

### Pattern 14: Buffer Overflow

**Symptoms:**
- Crashes
- Memory corruption
- Security vulnerabilities

**Common Causes:**
```c
// Wrong: No bounds checking
char buffer[10];
strcpy(buffer, user_input);  // Overflow if input > 10 chars
```

**Fix:**
```c
// Correct: Use safe functions
char buffer[10];
strncpy(buffer, user_input, sizeof(buffer) - 1);
buffer[sizeof(buffer) - 1] = '\0';
```

## Concurrency Issues

### Pattern 15: Deadlock

**Symptoms:**
- Program hangs
- No progress
- Multiple threads waiting

**Common Causes:**
```python
# Wrong: Circular lock dependency
lock1 = threading.Lock()
lock2 = threading.Lock()

# Thread 1
with lock1:
    with lock2:
        # ...

# Thread 2
with lock2:  # Deadlock!
    with lock1:
        # ...
```

**Fix:**
```python
# Correct: Consistent lock ordering
# Always acquire locks in same order
with lock1:
    with lock2:
        # ...
```

### Pattern 16: Lost Update

**Symptoms:**
- Data loss
- Concurrent modifications lost
- Inconsistent state

**Common Causes:**
```sql
-- Wrong: Read-modify-write without locking
SELECT balance FROM accounts WHERE id = 1;
-- Another transaction may modify balance here
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
```

**Fix:**
```sql
-- Correct: Use transactions with appropriate isolation
BEGIN TRANSACTION;
SELECT balance FROM accounts WHERE id = 1 FOR UPDATE;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
COMMIT;
```

## Performance Issues

### Pattern 17: N+1 Query Problem

**Symptoms:**
- Slow database operations
- Many redundant queries
- Poor performance

**Common Causes:**
```python
# Wrong: Query in loop
users = User.query.all()
for user in users:
    posts = Post.query.filter_by(user_id=user.id).all()  # N queries
```

**Fix:**
```python
# Correct: Use eager loading
users = User.query.options(joinedload(User.posts)).all()
for user in users:
    posts = user.posts  # Already loaded
```

### Pattern 18: Inefficient Algorithm

**Symptoms:**
- Slow execution
- High CPU usage
- Doesn't scale

**Common Causes:**
```python
# Wrong: O(n²) when O(n) possible
def has_duplicates(arr):
    for i in range(len(arr)):
        for j in range(i + 1, len(arr)):
            if arr[i] == arr[j]:
                return True
    return False
```

**Fix:**
```python
# Correct: O(n) using set
def has_duplicates(arr):
    return len(arr) != len(set(arr))
```

## Security Issues

### Pattern 19: SQL Injection

**Symptoms:**
- Unauthorized data access
- Data manipulation
- Security breach

**Common Causes:**
```python
# Wrong: String concatenation
query = f"SELECT * FROM users WHERE username = '{username}'"
cursor.execute(query)  # Vulnerable to injection
```

**Fix:**
```python
# Correct: Parameterized queries
query = "SELECT * FROM users WHERE username = ?"
cursor.execute(query, (username,))
```

### Pattern 20: XSS (Cross-Site Scripting)

**Symptoms:**
- Malicious scripts executed
- User data stolen
- Session hijacking

**Common Causes:**
```javascript
// Wrong: Unescaped user input
element.innerHTML = userInput;  // XSS vulnerability
```

**Fix:**
```javascript
// Correct: Escape or use textContent
element.textContent = userInput;

// Or use a sanitization library
element.innerHTML = DOMPurify.sanitize(userInput);
```

## Quick Reference

| Pattern | Symptom | Quick Fix |
|---------|---------|-----------|
| Off-by-one | Index errors | Check loop bounds |
| Null check | NullPointerException | Add null checks |
| Race condition | Intermittent failures | Add synchronization |
| Type mismatch | Wrong calculations | Explicit type conversion |
| Memory leak | Increasing memory | Clean up resources |
| N+1 queries | Slow DB operations | Use eager loading |
| SQL injection | Security breach | Parameterized queries |
| Deadlock | Program hangs | Consistent lock ordering |

## Prevention Strategies

1. **Use static analysis tools** - Catch issues before runtime
2. **Write tests** - Especially for edge cases
3. **Code reviews** - Fresh eyes catch patterns
4. **Follow best practices** - Learn from common mistakes
5. **Use type systems** - TypeScript, mypy, etc.
6. **Defensive programming** - Validate inputs, check assumptions
7. **Monitor production** - Catch issues early
8. **Learn from bugs** - Document and share patterns
