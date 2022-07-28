### Meetup Redux State Shape:
```js
store = {
    session: {
      id: {user's unique id},
      firstName,
      lastName,
      email
    },
    events: {
        eventId: {
            eventData,
            groupId: {group who created the event} 
            user: {user who is hosting event},
            venue: {
                venueData
            }
        },
    groups: {
        normalizedGroupData,
        users: {normalizedUserData},
        events: {normalizedEventData},
        }
    }
```