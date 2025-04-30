# Functional Requirements
## Actors
Book Taker
A user who wants to discover and collect books from nearby community boxes to read and enjoy for free.

Book Giver
A user who wants to donate their books by placing them in shared community boxes, helping spread access to culture and reduce waste.

## User Stories
See the list of all [user stories](https://github.com/lauuragarciam/Introduction-to-Software/labels/User%20Story).


## Use Cases
See the list of all [use cases](https://github.com/lauuragarciam/Introduction-to-Software/labels/Use%20Case).

## Domain Model
![Domain Model](https://raw.githubusercontent.com/lauuragarciam/Introduction-to-Software/refs/heads/main/UMLDiagram/domainDiagram.svg)

## Classes
### Person
A human being who is interested in sharing culture and wants to give or take a book.

### Book Giver
A person who donates books in book boxes.

### Book Taker
A person who collects books from book boxes.

### Book
A **physical** book that is placed into a box by a book giver. A book is always contained in a specific book box.

### Book Box
A public box where people can freely share and collect books. It holds multiple books and can receive donations or problem reports.

### Location
A geographic location defined by latitude and longitude coordinates. Used to describe the positions of book boxes and for route planning.

### Donation
A record of a book being donated by a book giver to a specific box. 

### Feedback
A short message left by a book taker explaining why they chose to pick up a particular book. 

### Problem Report
A report submitted by a person to indicate an issue with a book box. 

### Maintenance Team
A group responsible for handling problem reports. 

### Route
A computed path that helps a user navigate from their current location to a selected book box.

### Path
A part of a route that contains directional instructions. It may represent walking or driving steps that guide the user from point A to point B.

