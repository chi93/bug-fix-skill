# Advanced Debugging Techniques

A comprehensive guide to debugging strategies and techniques for effective bug diagnosis.

## Debugging Mindset

### The Scientific Method
1. **Observe** - Gather data about the bug
2. **Hypothesize** - Form theories about the cause
3. **Predict** - What would happen if hypothesis is true?
4. **Test** - Verify or refute the hypothesis
5. **Iterate** - Refine hypothesis based on results

### Key Principles
- **Reproduce First** - Can't fix what you can't reproduce
- **Simplify** - Reduce to minimal failing case
- **Isolate** - Narrow down the problem area
- **Verify** - Confirm your understanding at each step
- **Document** - Record findings as you go

## Debugging Techniques

### 1. Print/Log Debugging

**When to use:** Quick inspection of values and flow

**Technique:**
```python
# Strategic logging
print(f"DEBUG: Entering function with params: {params}")
print(f"DEBUG: State before operation: {state}")
print(f"DEBUG: Result: {result}")
```

**Best practices:**
- Use consistent prefixes (DEBUG, TRACE, etc.)
- Log inputs, outputs, and intermediate states
- Include timestamps for timing issues
- Remove or disable after debugging

### 2. Interactive Debugging

**When to use:** Complex logic, need to inspect state dynamically

**Tools:**
- **Python:** pdb, ipdb, pudb
- **JavaScript:** Chrome DevTools, VS Code debugger
- **Java:** IntelliJ debugger, Eclipse debugger
- **C/C++:** GDB, LLDB

**Key commands:**
```
break [location]  # Set breakpoint
continue          # Continue execution
step              # Step into function
next              # Step over function
print [var]       # Print variable
watch [var]       # Watch variable changes
backtrace         # Show call stack
```

**Workflow:**
1. Set breakpoint at suspected location
2. Run program until breakpoint
3. Inspect variables and state
4. Step through code line by line
5. Identify where behavior diverges from expected

### 3. Binary Search Debugging

**When to use:** Bug introduced by recent changes, large codebase

**Technique:**
```bash
# Git bisect to find problematic commit
git bisect start
git bisect bad                    # Current version has bug
git bisect good [known-good-commit]  # This version was fine
# Git will checkout middle commit
# Test if bug exists
git bisect good  # or git bisect bad
# Repeat until found
```

**Manual binary search:**
1. Identify range where bug could be (functions, files, commits)
2. Test middle of range
3. Narrow to half that has the bug
4. Repeat until isolated

### 4. Rubber Duck Debugging

**When to use:** Stuck, need fresh perspective

**Technique:**
1. Explain the problem out loud (to rubber duck, colleague, or yourself)
2. Describe what the code should do
3. Walk through what it actually does
4. Often the act of explaining reveals the issue

### 5. Differential Debugging

**When to use:** Works in one environment, fails in another

**Technique:**
1. List all differences between environments
2. Test each difference systematically
3. Identify which difference causes the bug

**Common differences:**
- Operating system
- Library versions
- Configuration settings
- Data differences
- Network conditions

### 6. Tracing and Profiling

**When to use:** Performance issues, understanding execution flow

**Tools:**
- **System calls:** strace (Linux), dtrace (macOS)
- **Function calls:** ltrace
- **Profiling:** Python cProfile, Chrome Profiler, perf

**Example:**
```bash
# Trace system calls
strace -o trace.log ./program

# Profile Python code
python -m cProfile -o profile.stats script.py
python -m pstats profile.stats
```

### 7. Memory Debugging

**When to use:** Crashes, memory leaks, corruption

**Tools:**
- **Valgrind** - Memory error detection
- **AddressSanitizer** - Fast memory error detector
- **Heap profilers** - Memory usage analysis

**Example:**
```bash
# Check for memory leaks
valgrind --leak-check=full ./program

# Use AddressSanitizer
gcc -fsanitize=address -g program.c
./a.out
```

### 8. Network Debugging

**When to use:** API issues, network failures

**Tools:**
- **curl** - Test HTTP requests
- **Wireshark** - Packet analysis
- **tcpdump** - Network traffic capture
- **Postman** - API testing

**Example:**
```bash
# Test API endpoint
curl -v -X POST https://api.example.com/endpoint \
  -H "Content-Type: application/json" \
  -d '{"key": "value"}'

# Capture network traffic
tcpdump -i any -w capture.pcap port 80
```

### 9. Time-Travel Debugging

**When to use:** Complex state changes, race conditions

**Tools:**
- **rr** (Record and Replay) - Linux
- **WinDbg Time Travel** - Windows
- **Undo** - Commercial tool

**Concept:**
- Record program execution
- Replay and step backwards
- Inspect state at any point in time

### 10. Assertion-Based Debugging

**When to use:** Verify assumptions, catch bugs early

**Technique:**
```python
def process_data(data):
    assert data is not None, "Data cannot be None"
    assert len(data) > 0, "Data cannot be empty"
    assert all(isinstance(x, int) for x in data), "All items must be integers"

    # Process data
    result = sum(data)

    assert result >= 0, "Result should be non-negative"
    return result
```

## Debugging Strategies by Bug Type

### Logic Errors

**Symptoms:** Wrong output, incorrect behavior

**Approach:**
1. Verify inputs are correct
2. Check conditionals and loops
3. Trace execution path
4. Verify calculations
5. Check for off-by-one errors

### Race Conditions

**Symptoms:** Intermittent failures, timing-dependent

**Approach:**
1. Add logging with timestamps
2. Use thread-safe debugging tools
3. Add delays to expose race
4. Use synchronization primitives
5. Review shared state access

### Memory Issues

**Symptoms:** Crashes, corruption, leaks

**Approach:**
1. Use memory debugging tools (Valgrind, ASan)
2. Check for buffer overflows
3. Verify pointer usage
4. Check allocation/deallocation pairs
5. Look for use-after-free

### Performance Issues

**Symptoms:** Slow execution, high resource usage

**Approach:**
1. Profile to find hotspots
2. Check algorithmic complexity
3. Look for unnecessary work
4. Check for memory leaks
5. Analyze I/O patterns

### Integration Issues

**Symptoms:** Works in isolation, fails when integrated

**Approach:**
1. Verify API contracts
2. Check data formats
3. Verify error handling
4. Test with real data
5. Check version compatibility

## Advanced Techniques

### Conditional Breakpoints

Set breakpoints that only trigger under specific conditions:

```python
# Python pdb
import pdb
if suspicious_condition:
    pdb.set_trace()
```

```javascript
// Chrome DevTools
// Right-click breakpoint → Edit breakpoint
// Add condition: user.id === 123
```

### Watchpoints

Break when a variable changes:

```gdb
# GDB
watch variable_name
```

### Reverse Debugging

Step backwards through execution:

```gdb
# GDB with rr
rr record ./program
rr replay
reverse-step
reverse-continue
```

### Core Dump Analysis

Analyze crashes post-mortem:

```bash
# Generate core dump
ulimit -c unlimited
./program  # Crashes and generates core

# Analyze with GDB
gdb ./program core
backtrace
info locals
```

## Debugging Checklist

### Before You Start
- [ ] Can you reproduce the bug?
- [ ] Do you have the exact error message?
- [ ] Do you know what changed recently?
- [ ] Have you checked the logs?

### During Debugging
- [ ] Have you formed a hypothesis?
- [ ] Are you testing one thing at a time?
- [ ] Are you documenting your findings?
- [ ] Have you verified your assumptions?

### Before You Finish
- [ ] Does the fix address the root cause?
- [ ] Have you tested the fix thoroughly?
- [ ] Have you added a regression test?
- [ ] Have you documented the fix?

## Common Debugging Mistakes

### Mistake 1: Changing Multiple Things at Once
**Problem:** Can't tell what fixed it
**Solution:** Change one thing, test, repeat

### Mistake 2: Not Reproducing First
**Problem:** Can't verify fix works
**Solution:** Always reproduce before fixing

### Mistake 3: Assuming Instead of Verifying
**Problem:** Wrong assumptions lead astray
**Solution:** Verify every assumption

### Mistake 4: Giving Up Too Soon
**Problem:** Miss the solution
**Solution:** Take breaks, try different approaches

### Mistake 5: Not Documenting
**Problem:** Forget what you tried
**Solution:** Keep notes as you debug

## Debugging Tools Reference

### General Purpose
- **GDB** - GNU Debugger (C/C++)
- **LLDB** - LLVM Debugger (C/C++, Swift)
- **VS Code Debugger** - Multi-language
- **Chrome DevTools** - JavaScript

### Language-Specific
- **Python:** pdb, ipdb, pudb, PyCharm debugger
- **JavaScript:** Chrome DevTools, Node.js inspector
- **Java:** IntelliJ debugger, Eclipse debugger, jdb
- **Ruby:** byebug, pry
- **Go:** delve
- **Rust:** rust-gdb, rust-lldb

### Specialized
- **Valgrind** - Memory debugging
- **strace/dtrace** - System call tracing
- **Wireshark** - Network analysis
- **perf** - Performance profiling
- **rr** - Record and replay

## Tips for Effective Debugging

1. **Start with the error message** - It often tells you exactly what's wrong
2. **Check recent changes** - Bug likely in recent code
3. **Simplify** - Remove complexity until bug disappears
4. **Take breaks** - Fresh perspective helps
5. **Ask for help** - Another pair of eyes can spot issues
6. **Learn from each bug** - Improve your debugging skills
7. **Use version control** - Git bisect is powerful
8. **Write tests** - Prevent regression
9. **Read the documentation** - Understand what code should do
10. **Trust the computer** - It does exactly what you told it

## Resources

- **Books:**
  - "Debugging" by David Agans
  - "The Art of Debugging with GDB, DDD, and Eclipse"

- **Online:**
  - GDB Tutorial: https://www.gnu.org/software/gdb/documentation/
  - Chrome DevTools: https://developer.chrome.com/docs/devtools/

- **Videos:**
  - "The Debugging Mindset" talks
  - Tool-specific tutorials on YouTube
