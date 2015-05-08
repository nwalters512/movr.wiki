This page documents some of the reasoning behind why and how Movr was developed.

## The problem

In my high school, we have a unique block of time called "Seminar" that functions somewhat like a study hall. During seminar, which all students have concurrently, students are allowed to move around the building to seek help from teachers, meet with other students to work on projects, and so on.

"Mover books" were used by students to plan and organize their seminar time. If they wanted to move somewhere during seminar, they had to get a teacher's advanced approval in the form of a stamp on their mover book. Before moving during seminar, students filled out another sheet with their planned schedule (basically an ordered list of the places they were going); that sheet remained in their seminar homeroom. Then, while moving, they had to be signed in and out of every place they went to. This system was implemented for a number of reasons:

+ It allowed teachers to get a sense of how many students would be coming to their room during seminar
+ It allowed teachers to track how long it took students to move from one place to another
+ It prevented students from simply wandering around the school for long periods of time during seminar
+ It made it easy for students to be located in case of an emergency because a list of all the places they would be going in seminar remained in their seminar homeroom

However, the system had a number of disadvantages

+ It was inflexible: changing the order of the places they would visit was difficult
+ It was a hassle for students to have to run around the building to find their teachers and get the necessary stamps in the 10 minutes before seminar
+ It was a hassle for teachers to have to take time away from working with students to stamp students in/out

## The solution

The basic idea of Movr emerged from a Student Principal Advisory Meeting when someone proposed that mover books could be done electronically. This would work especially well since our district was in the process of rolling out iPads to every single student; this would mean that all students would have the means to access an electronic mover pass. However, I thought it was highly unlikely that the district would take it upon themselves to develop such a piece of software, so I decided to do so for them. And thus, Movr was born.

### Passes

In its most basic form, a pass represents an intent to move somewhere during seminar. A pass consists of a date that the pass will be used and a location that a student wants to move to. It can optionally require advance permission from someone at the desired destination.

### Locations

Describing real-life spaces digitally can be a tricky problem. This is especially true of seminar, where a single physical location can house multiple moving destinations (think of how the library used to hold several different Academic Resource Centers) and single physical locations can be known by multiple names (for instance, E108 is also known as the band room).

Locations are described primarily be a "name", which is the official name of a space (for instance, a room number or "Library"). Locations can also have aliases, which is other names that the location can have (the location named E108 would have an alias of "Band room", and the location named "Library" could have aliases of "Math ARC", "English ARC", etc.). This system makes it easy for students to search for a location by any name it's known by while still having all the names of a location point to a single location model in the database.