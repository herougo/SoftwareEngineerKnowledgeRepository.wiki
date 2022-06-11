Do this instead of having the single condition.
```javascript
const meetingHasStarted = new Date() > new Date(meeting.startTime);
const hasCreatedMeeting = userId === meeting.creatorId;
const hasCancelPermission = hasCreatedMeeting ||
  (!! meeting.permissions && meeting.permissions.canCancel)
const showCancelButton = !meetingHasStarted && hasCancelPermission;
```