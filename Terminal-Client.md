# .pomocrc
```
[issues]
type=pivotaltracker
project_id=1
api_key=123

[timer]
pomodoro_length=30
```
```
pom start 1234 -m "Starting work on a pomodoro" -t 30
pom stop
pom create -m "Figure this thing out." -t 20
pom pause
pom bug -m "The user is being logged out."
pom list
pom show 1234
pom reply 1234 -m "This is something."
pom stream
```