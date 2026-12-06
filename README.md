# Trip and activity register

Portfolio project in IDATT1003 Programming 1 (NTNU, autumn 2026): a text based application
for logging trips and activities, with a register of loggers, groups, and local sharing of
activities.

**Status:** part 3 in progress. Every level 1 and 2 function can be reached from a numbered
menu, and wrong input is handled without crashing. The registers start out with test data.
Own extensions, refactoring notes and the user test remain.

## Build and run

Requires JDK 25 and Maven 3.9.

```
mvn compile exec:java                                    # compile and start the application
mvn test                                                 # run the unit tests
```

## Project structure

```
pom.xml                          Maven setup with the versions required by the assignment
src/main/java/edu/ntnu/idi/idatt
  ActivityRegisterApp.java       main(): creates the UI, calls init() and start()
  model/Activity.java            entity class: one logged trip or activity, and who it is shared with
  model/Person.java              entity class: a logger and possible recipient
  model/Group.java               entity class: a named group of persons
  registry/ActivityRegister.java holds all activities: add, remove, sorted list, searches, statistics
  registry/PersonRegister.java   holds all persons, looked up by name
  registry/GroupRegister.java    holds all groups, looked up by name
  ui/TextUserInterface.java      menu, carries out each choice and prints the results
  ui/InputReader.java            reads and checks keyboard input, asks again until it is valid
src/test/java/edu/ntnu/idi/idatt   unit tests, one test class per model and register class
src/doc/plantuml/                PlantUML sources, *.puml (not created yet)
docs/uml/                        generated PNG diagrams for the report (not created yet)
```

Planned packages, to keep the layers apart (UI → registers → entities, never the other way):

| Package    | Contents                                                    | Unit tested |
|------------|-------------------------------------------------------------|-------------|
| `model`    | Entity classes: `Activity`, `Person`, `Group`               | Yes         |
| `registry` | Register classes holding and searching collections of entities | Yes      |
| `ui`       | Menu/commands, input reading, printing                      | No          |

Class names other than `Activity`, `Person` and `Group` (which the assignment suggests) are
my own choice, and so is the theme of the register (mountain trips, cycling, city walks ...).
Decide the theme before writing `Activity`, because it determines the extra fields.

## Requirements checklist

### Level 1 (MVP)

- [ ] Create an activity with: name of the logger, title, description, date and time of registration
- [ ] Print all activities in a structured, readable way
- [ ] Search for activities on a given date
- [ ] Delete activities

### Level 2 (needed for A/B)

- [ ] Own register of loggers; choose among earlier loggers when creating an activity
- [ ] Groups of loggers: name, one or more members, add and remove members
- [ ] Share an activity with selected loggers or with a group
- [ ] Mark an activity as private or shared
- [ ] Show activities shared with a given logger
- [ ] Search by period (from date, to date)
- [ ] Search by logger
- [ ] Search by a word in title or description
- [ ] Statistics: number of activities per logger, shown as a table

### Own extensions (count positively)

Pick a few that fit the theme, for example: activity type, duration or distance, rating 1–5,
location, unshare an activity, shared vs. private counts in the statistics.

### Limitations set by the assignment

Text based only, runs from IDE and command line, single machine, no network, no file
handling, no inheritance/interfaces, no self-made exception classes.

## Plan

The plan follows the three parts of the assignment. Commit after every step, with a message
that says what changed. Push often.

### Step 0 – Repository

- [x] Create the repository from the course template on NTNU GitHub (see Canvas, "Opprette
      Mappe-prosjektet fra GitHub") and connect this project to it
- [x] Install JDK 25 (the machine currently has JDK 21, which cannot build with `release 25`)
- [x] Install the CheckStyle (Google checks) and SonarQube plugins in the IDE
- [x] First commit and push

### Step 1 – Entity class `Activity` (part 1)

- [x] Choose fields and data types; `LocalDateTime` for date and time
- [x] Decide which fields are fixed at creation and which can change afterwards
- [x] Set-methods for all fields, validating their parameter, but only the ones that should
      be changeable are `public`; the constructor uses the set-methods
- [x] Throw fitting exceptions on invalid data, not `IllegalArgumentException` everywhere
- [x] Class Javadoc: role, fields with reasons for the data types, mutability, strategy for invalid data
- [x] `ActivityTest` with positive and negative tests
- [x] `start()` creates 3–4 activities and prints them through a separate print method
- [x] Tag `v0.1.0`

### Step 2 – Activity register (part 2, level 1)

- [x] Choose the collection class (`ArrayList`, `HashMap`, `HashSet` ...) and write down why
- [x] Add, delete, search by date, and access to all activities sorted by date/time
- [x] Do not hand out the internal collection itself (return an iterator or a copy)
- [x] Write the test plan in the Javadoc of the test class first, then the tests
- [x] `init()` creates the register, `start()` fills it with test data and prints an overview
- [x] Tag `v0.2.0`

### Step 3 – Loggers, groups and sharing (part 2, level 2)

- [x] `Person` and a person register; `Activity` refers to a `Person` object instead of a name
- [x] `Group` with name and members, add/remove member; a group register
- [x] Model sharing: private/shared, and who it is shared with (persons and/or groups)
- [x] Remaining searches (period, logger, word) and statistics per logger
- [x] Tests for every new class, positive and negative
- [x] Tag `v0.3.0`

### Step 4 – User interface and own touch (part 3)

- [x] Choose menu or commands; build it in `TextUserInterface`
- [x] Every level 1 and 2 function reachable from the UI
- [x] Robust input: wrong menu choice, text where a number is expected, invalid date, empty
      input. The program never crashes on user input, and exceptions from the lower layers
      are caught here and turned into understandable messages
- [x] Own extensions
- [x] Refactor for coupling and cohesion; note what the code looked like before and why it
      changed (needed in the report)
- [x] Let someone else try the program and note what they struggled with (user test for the report)

### Step 5 – Finish

- [x] CheckStyle reports no (or minimal) violations
- [x] `mvn compile` and `mvn test` pass on a fresh clone
- [x] Javadoc on every public class and method, including get- and set-methods
- [x] Version in `pom.xml` set to `1.0.0`, tag `v1.0.0`, push with tags
