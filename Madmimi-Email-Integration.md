Create from the discussion around issue #296 

## Current status
Draft only, do not code yet without signoff from Dom+Eli

## User story
**As an administrator, I want people to be automatically subscribed to our mailing list provider, Madmimi, when people click the checkbox for 'send me updates about EventName'**

## Requirements
* Support multiple mailing list providers with a base class for mailing list providers
* Support multiple mailing lists (i.e. main promo list, staff newsletter, etc)
* Daemonized support

note: we should only write Madmimi support, but other people might want to drop in their own mailing list providers later.

note2: Dom: I think we should change the wording on the email checkbox to something like the following: **I would like to subscribe to the newsletter**.  This implies that when a user checks the box they are getting subscribed, and when they leave it blank, no action is taken.  **More importantly**, it implies that when they leave it blank it does NOT imply that uber will unsubscribe them.  I'd prefer to let our mailing list provider deal with the unsubscription process, which is easy enough.  On forms where attendees can edit/transfer their registrations, if the box was previously checked, we just don't display it.

## Implementation thoughts:
### New table/model called EmailSubscriptions.  
Holds the following columns:
* Attendee ID (foreign key)
* List subscriptions: An array of lists they are subscribed to (i.e. lists #0, #1, #4)

This table holds the current state of what we think

### Email list provider base class.  Something like:

```
class EmailMailingListProvider:
  def subscribe(email_addr):
  def unsubscribe(email_addr):
```

And then we have our specific provider, MadMimi:

```
class MadMimi(EmailMailingListProvider):
  def subscribe(email_addr):
     ... actually do stuff ...
  def unsubscribe(email_addr):
     ... actually do stuff ...
```

### Email Subscriber Daemon

This wakes up and compares the requested subscription state (i.e. attendee checked the checkbox) with our known state (i.e. database says we dont think they are currently subscribed).

If they requested to be subscribed and they aren't currently subscribed, we subscribe them and mark them as subscribed.

Bonus points if this daemon instead of subscribing people right here instead kicks off a bunch of queued actions in the database which can have some sanity checks on them (i.e. uber sends an email to ask for confirmation that we want to subscribe 10,000 test email addresses to our production mailing list service from our Vagrant install)  (this is an entire different feature request)