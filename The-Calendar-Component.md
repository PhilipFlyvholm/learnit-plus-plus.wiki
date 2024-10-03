# How to setup the custom calendar

The injected calendar from Learn++ uses iCalendar (iCal) subscriptions to display your calendar. These subscriptions are given via URLs to the calendar. Both TimeEdit and LearnIt (moodle) have iCal links available. Other calendars such as Google Calendar or ITU Student Council also provide iCal subscriptions.

*Quick links:*
- [General calendar settings](#calendar-settings)
- [Setup with Timeedit](#setting-up-timeedit)
- [Setup with LearnIt Calendar (Moodle Calendar)](#setting-up-learnit-calendar-moodle-calendar)

*** 

## Calendar Settings

### Student Council events

Student council events can automatically be loaded via the "Show Student Council Events" setting. This settings adds a subscription to: "https://studentcouncil.dk/subscribe". If you would like more control over this event then you can add the URL manually.

There are some different settings you can change under the "Settings" tab.

### Show weekends
By default weekends are not shown since most events will be on weekdays. This can be overridden by checking this box. Some events are in the weekend and will **not** be shown if this option is not choosen.

### Calendar initial view
There are three different views. By default this is set to the "Week" view, however, both "Month" and "Day" views are available.

### Slot settings
*These settings are only valid for the "week" and "day" views!*
There are three settings for the slots. These slots refer to the avaiable event area. By default is the duration of a slot 30 minutes and events are only shown between 08:00 and 20:00. Events outside of specified slot times are shown at the top.
The "Slot min time" and "Slot max time" require the format HH:MM:SS (example: "08:00:00"), while the "Slot duration" requires the format "HH:MM" (example 00:30).

***

## Setting up Timeedit

1. Go to https://cloud.timeedit.net/itu/web/public/ri1Q57.html
2. Choose your subjects
3. Press "Show schedule"
4. Press "Subscribe" in the top right corner and copy the URL.

![image](https://github.com/user-attachments/assets/ad5064e8-2e9c-411a-af9c-24a06589ea3a)

5. Now head to LearnIt
6. Press the "Settings" button in the top right corner in the calendar component
7. Give your new calendar a name and paste the TimeEdit URL
8. Press "Add"

![image](https://github.com/user-attachments/assets/8cf13649-cab5-4e55-805f-04b7af9ab500)

9. Done!
10. (Optional: Customize the rest of the settings)


***

## Setting up LearnIt Calendar (Moodle Calendar)

1. Go to https://learnit.itu.dk/calendar/export.php
2. Select "Events related to courses"
3. Select "This month" or "Recent and next 60 days"
4. Press "Get Calendar URL" (Not the "Export" button)
5. Copy the URL

![image](https://github.com/user-attachments/assets/1d30e0e6-5bd7-4e65-9795-3076add3dc93)

6. Now head to LearnIt
7. Press the "Settings" button in the top right corner in the calendar component
8. Give your new calendar a name and paste the LearnIt URL
9. Choose either "All events" or "Activities only". This is an option unique to LearnIt URLs giving the possibility of only having Activities. Activities in this case means all events that are NOT Lectures or Exercises. This is useful if you want to use the LearnIT calendar for assignment deadlines.
10. Press "Add"

![image](https://github.com/user-attachments/assets/d9a06ade-fdd1-42b1-8fa0-23ce02e92181)


10. Done!
11. (Optional: Customize the rest of the settings)




