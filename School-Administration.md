# School Administration endpoints
## Employees
Returns a paged list of employees satisfying provided criteria.
### ER Diagram
[[https://github.com/kmdstudica/external-api-examples/blob/master/docs/employees-diagram.png|alt=ER Diagram]]

## Rooms
Returns paged list of rooms for given institution number.
### ER Diagram
[[https://github.com/kmdstudica/external-api-examples/blob/master/docs/rooms-diagram.png|alt=ER Diagram]]
### Room type values
* ClassRoom = 1,
* Lab = 2,
* Workshop = 3,
* Gym = 4,
* Auditorium = 5,
* MeetingRoom = 6,
* Other = 7

## School hours plans
Returns paged list of school hours plans for given institution number.
### ER Diagram
[[https://github.com/kmdstudica/external-api-examples/blob/master/docs/schoolhoursplans-diagram.png|alt=ER Diagram]]
### Education Association type values
* WholeInstitution = 0,
* EducationGroup = 1,
* NoAssociation = 2

## School hour entry
Returns paged list of school hour entry for given institution number.
### ER Diagram
[[https://github.com/kmdstudica/external-api-examples/blob/master/docs/schoolhourentry-diagram.png|alt=ER Diagram]]
### School hour entry types
* Break = 0,
* Lecture = 1