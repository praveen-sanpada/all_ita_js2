# Python — 50+ Topics & Questions

## Important Topics

- Data model: mutability, hashability, equality
- Core types & containers (list/tuple/dict/set/deque)
- Functions: *args/**kwargs, default/keyword-only
- Closures, decorators, descriptors, context managers
- Iterators vs iterables; generators; yield from
- Asyncio: event loop, tasks, gather vs as_completed, cancellation
- Threading vs multiprocessing vs asyncio; GIL
- Typing: generics, Protocol, Union, Literal, TypedDict
- Exceptions & custom hierarchies; contextlib
- Dataclasses, attrs, pydantic
- I/O, files, pathlib, csv/json
- HTTP (requests/httpx), retries, timeouts
- SQLAlchemy ORM/Core; transactions; N+1
- Testing with pytest; fixtures, parametrize, mocks
- Packaging: pyproject.toml, wheels, virtualenv/poetry
- Performance & profiling: cProfile, line_profiler, numba
- Logging & structured logs; OpenTelemetry basics
- Datetime/timezone; pytz/zoneinfo; naive vs aware
- Regex performance & pitfalls
- Subprocess and shell safety


## Interview Questions (50)

1) Explain Python’s data model and how mutability affects hashing and equality.
2) List differences between list, tuple, and array('i'); when to use each.
3) How do dictionaries handle collisions and preserve insertion order?
4) Show three idioms to merge dictionaries and compare complexity.
5) Explain *args/**kwargs and keyword-only parameters; provide examples.
6) Write a decorator that adds retries with exponential backoff and jitter.
7) Implement a context manager for timing code via class and @contextmanager.
8) Iterator vs iterable—explain and implement a custom iterator.
9) When to use generator expressions vs list comprehensions; memory tradeoffs.
10) Explain 'yield from'; how does it delegate to subgenerators?
11) Describe asyncio event loop phases; microtasks vs callbacks ordering.
12) asyncio.gather vs as_completed—differences and use cases.
13) How to cancel a group of tasks and ensure cleanup executes?
14) Threading vs multiprocessing vs asyncio—decision matrix and examples.
15) What is the GIL; when is it released; how to work around CPU-bound limits?
16) Explain dataclasses: frozen, slots, default_factory; compare to attrs.
17) What is a descriptor; demonstrate @property vs manual descriptor.
18) Pydantic vs dataclasses: validation, performance, ergonomics trade-offs.
19) How to design an exception hierarchy for a library; wrapping 3rd-party errors.
20) Difference between deepcopy and shallow copy; implement __deepcopy__.
21) Explain typing.Protocol (structural typing) vs ABC (nominal).
22) When to enforce types at runtime; pros/cons of beartype/pydantic.
23) SQLAlchemy session lifecycle; avoiding N+1; eager vs lazy loading.
24) Design a resilient HTTP client with timeouts, retries, and circuit breaker.
25) Implement an LRU cache manually; compare to functools.lru_cache.
26) How to stream huge CSV/JSON safely; backpressure considerations.
27) Datetime pitfalls: timezones, DST; best practices for storage and display.
28) Regex catastrophic backtracking—how to detect and avoid.
29) Subprocess.run vs Popen; escaping; avoid command injection.
30) pyproject.toml vs setup.cfg vs setup.py—modern packaging flow.
31) Dependency management: lock files (pip-tools/poetry); constraints files.
32) Structured logging patterns; JSON logs and correlation IDs.
33) Use contextlib.ExitStack to manage multiple resources dynamically.
34) How to use memoryview and array for zero-copy operations.
35) Implement a bounded worker pool with asyncio.Semaphore.
36) What are contextvars; how to carry request-scoped values across awaits?
37) How to benchmark code (timeit/pytest-benchmark) and interpret results.
38) cProfile and line_profiler usage; finding hot paths and optimizing.
39) Vectorize Python loops with NumPy; when to reach for Numba/Cython.
40) Write a safe file downloader with checksum verification and resume.
41) Explain __new__ vs __init__; when to override __new__.
42) How to design a plugin system (entry points) and discover plugins.
43) What is __slots__; impact on memory, inheritance, and pickling.
44) Contextlib.suppress/nullcontext real-world use cases.
45) Differences between requests and httpx; HTTP/2, connection pools.
46) Implement exponential backoff with decorrelated jitter for HTTP calls.
47) How to guard against command injection when shelling out from Python.
48) Best practices for configuration: env > files > CLI; precedence & schema.
49) When to use asyncio.Queue vs Janus; producer/consumer patterns.
50) What is top-level await (in REPL/Notebooks) and its caveats?
