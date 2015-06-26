## Iteration Goal

1. Developing the android app and making sure it notifies the user of new volunteering requests.
2. Creating the DB models for the requests.
3. Improving UIs and connecting them with DB models (dataStore) - Like: Creating the table of request that will be shown to volunteers, matching volunteer and request.
4. Edit information - Volunteers (users) should be able to edit their information in our DB (Such as: Phone, Name, Car...)

## Iteration Result
Result can be found in our distribution: [HelpAPP](http://helpapp-seproject.appspot.com/)

And in our github: [Iteration3](https://github.com/chenbachar/HelpApp/tree/master/src/versions/Iter3/helpapp-seproject)

1. _Notification got complicated and therefore postponed to the next iteration (Iter4)._
2. Server is now accepting requests and adds it to the DB.
3. created **crone jobs** (scheduled job) that deletes requests entries from DB every 24 hours.
4. Volunteers can now see opened requests depends on where they want to volunteer (area-wise).
5. Volunteers can now edit their personal information, thus updating the DB.
6. Volunteers can now change their status to offline; **will be used later for notifications**
7. Created a QR code so people can get our android app by scanning it from our repository or website.

**_We were expected to finish the notifications in this iteration but it got complicated, therefore we had to compensate and implement other new features like a scheduled task and more._**

## Team Cooperation

Our cooperation improved in this iteration. We worked hard and finished a lot !
We planned the work and gave everyone a job this time, so everyone knew they had to provide results to not disappoint the team.
Great work.

## Iteration progress
[Task Board - Iter3](https://huboard.com/chenbachar/HelpApp#/milestones?milestone=%5B%22Iter3%22%5D)

[Issues](https://github.com/chenbachar/HelpApp/issues?q=is%3Aissue+milestone%3AIter3+is%3Aopen)

## Planning next iteration - Iter4 - Last Iteration.

The next iteration will concentrate on the following:

1. Developing the android app and making sure it notifies the user of new volunteering requests.
2. Checking everything is working properly (since it is the last iteration).