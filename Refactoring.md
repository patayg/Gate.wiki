# Refactoring ideas

## Fail early and fail loudly
The GATE source code is full of default and fallback values (e.g. when a file is missing). A research software shall **fail** when it encounters an error, not continue from some assumed "fair" state (remember, GATE is used even for radiotherapy!!).

## Logging facilities
```c++
if (nVerboseLevel > 2)
    G4cout << "SomePartOfCode::MessageText" << G4endl;
```
already available solution:
```c++
GateMessage("PartOfCode", loglevel, "messagetext")
```