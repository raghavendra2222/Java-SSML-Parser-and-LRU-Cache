# Speechify Core Experience Functional Test (Java)

## Project Overview

The project's goal is to implement an LRU Cache, an SSML Parser, and a helper function for converting an SSML Node Tree to a plain text string.

---

## Task Details

The questions to solve are in `src/main/java/com/speechify` and the tests can be found in `src/test/java`

### Implementation Checklist

- [ ] createLRUCache: Implement a LRU Cache Provider with `get` and `set` methods.
- [ ] parseSSML: Implement a SSML Parser that takes a SSML string and returns a SSML Node Tree.
   -  **Do NOT use or refer to any pre-existing XML parsing libraries.**
- [ ] ssmlNodeToText: Implement a function that takes a SSML Node Tree and recursively converts it to a plain text string.
