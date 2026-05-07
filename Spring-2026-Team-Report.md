## Summary
Snap!Con is a conference held every year for creators and users of Snap!, the drag and drop programming language. The website has two main users. Admins can create conferences and set, accept, and modify events for those conferences, while attendees can propose events, view their own schedule, and purchase tickets to the conference. Most of our work this semester focused on the admin side of the app, where we implemented features such as duplication of conferences and events as well as tentative accepting of events. However we also migrated to a new version of Stripe for client checkouts, as well as fixed many different bugs with the application.

## Epics and Major Features Completed

Tentative Acceptance of Events - [PR #74](https://github.com/cs169/snapcon/pull/74)

Event Duplication - [PR #60](https://github.com/cs169/snapcon/pull/60)

Conference Duplication - [PR #59](https://github.com/cs169/snapcon/pull/59)

Stripe API update - [PR #58](https://github.com/cs169/snapcon/pull/58)

Bug Fixes
* [PR #71](https://github.com/cs169/snapcon/pull/71)
* [PR #63](https://github.com/cs169/snapcon/pull/63)
* [PR #62](https://github.com/cs169/snapcon/pull/62)
* [PR #52](https://github.com/cs169/snapcon/pull/52)

Here's a link to our [final presentation](https://docs.google.com/presentation/d/1wWgdDunXySBtOf1iQrhBzlLpHscRceOtkEZhUZE4BQs/edit?usp=sharing) that shows some (but not all) of what we worked on

## Future Work

There are plenty of open issues for the future. Notably the CI is not green, owing to a few failing tests that could be fixed up. Additionally there is an upstream merge from OSEM that might be nice to have done. 

## Advice and Notes to the Next Team

Make sure to get the app up and running locally ASAP. Since the app runs on Rails 3.x.x, sometimes computers will complain about it, so make sure to deal with that early. Professor Ball `@cycomachead` is a really great resource so make sure to utilize him whenever you feel stuck or do not know what to do. Meet early, meet often, and good luck!

_Last updated by `@Ethan-Stone1`_