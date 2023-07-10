### Introduction

***

There are two different uses for PlaceholderAPI in PlayerPoints. The first is to use the custom placeholders provided by TheDragon, which can be found below. The second is the ability to use any placeholder in any message in TheDragon. These messages can be edited in your local file.


### Placeholders
***

| Placeholder     | Description  |
|--------------------|------------|
| %thedragon_time%             | This placeholder returns the countdown to the next event.       |
| %thedragon_<type>_state%            | This placeholder provides the status of the dragon and the task configuration, whether daily, weekly, or monthly.   |
| %thedragon_player_damage%              | This placeholder displays your top damage, stored in SQLite.       |
| %thedragon_player_currentdamage%              | This placeholder shows your current damage generated to the dragon, which is reset every time the dragon dies.       |
| %thedragon_top_[1-3]_name%              | Placeholder to retrieve the name of the top 3 in damage.       |
| %thedragon_top_[1-3]_damage%              | Placeholder to retrieve the damage of the top 3.       |
| %thedragon_state_active%             | It will display "Yes" if the event is active or "No" if the event has not started yet.       |

### Placeholders Time

The following placeholders are focused on time, days, hours, minutes and seconds.

***


| Placeholder Time    | Description  |
|--------------------|------------|
| %thedragon_time:days%             | This placeholder will only give you the remaining days.        |
| %thedragon_time:hours%             | This placeholder will only give you the remaining hours.        |
| %thedragon_time:minutes%             | This placeholder will only give you the remaining minutes.        |
| %thedragon_time:seconds%             | This placeholder will only give you the remaining seconds.       |