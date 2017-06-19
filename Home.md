# Welcome to the gladiator wiki!

Gladiator is DoSomething.org's competition platform built on the Laravel Framework. It allows admins to manage competitions at scale for our members.

## Concepts
There are three "concepts" in Gladiator Waiting Rooms, Contests, and Competitions.
***

**CONTESTS**

When an admin wants to add competition support to a campaign, they create a Contest on gladiator. Contests are the big "bucket" that hold smaller competitions. A campaign/campaign run is associated with one Contest. A Contest **has one** Waiting Room and **has many** Competitions.

**WAITING ROOMS**

When a user joins a Competition we first put them into a waiting room. A Waiting Room is either open or closed. When an admin sets up a new contest for a campaign, they also set the `signup_start_date` and the `signup_end_date` and those dates are used to determine if the Waiting Room is open or closed. When the Waiting Room is open, users are can be added. When it is closed, we do not allow people to signup for the Contest. Every Waiting Room **belongs to one** Contest.

**COMPETITIONS** 

Competitions are groups of competitors that actually compete agains each other. Users get added to Waiting Rooms and then they are split into smaller Competitions. Admins are allowed to select how a Waiting Room should be split by specifying the max number of users allowed in a Competition. They also can set the end date for Competitions, and specify the day of the week that leaderboard messages will be sent for this group. 

Waiting Rooms can be split on a rolling basis. After an admin splits a Waiting Room into Competitions, if the Waiting Room is still open, we will continue to collect signups. The admin can then split the Waiting Room into more Competitions and customize the settings for this new set of Competitions as they need. 

## API

Please refer to the [API Documentation](https://github.com/DoSomething/gladiator/tree/master/documentation)