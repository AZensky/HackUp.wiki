## Welcome to the meetup-clone wiki!

### Database Schema: 
![meetup_diagram](https://user-images.githubusercontent.com/95510710/180514917-6355d979-f725-44d1-b62d-ec5394c002ec.png)

### Meetup Store Shape:
```js
store = {
    session: {},
    events: {
        eventId: {
            eventData,
            groupId: "groupType string", //this is categoryId in the db schema image
            user: {user who is hosting event},
            venue: {
                venueData
            }
        optionalOrderedList: []
        },
    groups: {
        normalizedGroupData,
        users: {normalizedUserData},
        events: {normalizedEventData},
        optionalOrderedList: []
        }
}
```

### Features List
- Events
- Groups

### Getting Started

- Clone the repo
- Open up two terminals, one for the backend, and one for the frontend
- cd into backend, run npm install, and then npm start
- cd into frontend, run npm install, and then npm start