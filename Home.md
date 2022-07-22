Welcome to the meetup-clone wiki!

Database Schema: 
![meetup_diagram](https://user-images.githubusercontent.com/95510710/180514917-6355d979-f725-44d1-b62d-ec5394c002ec.png)

Meetup Store Shape:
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
    rsvps: {
        rsvpId: {
            rsvpData,
            user: {userData},
            event: {eventData}
        },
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
