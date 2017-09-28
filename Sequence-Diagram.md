## Sequence Diagram 1
**Name:** Sign Up

**Actor:** Guests

**Preconditions:** User must have an email address.

**Action Steps:** 

1. Unregistered user clicks on "Sign Up Now" button, if he/she's on mobile.
2. User enters a valid username, an email address and a password and proceeds. 
3. User confirms his/her account via confirmation email sent by the system.

**Postconditions:**

* User is now a Registered User. 
![Sequence Diagram 1](https://github.com/bounswe/bounswe2017group11/raw/master/resources/sequence_diagrams/sequence1.png)



## Sequence Diagram 3
**Name:** Search

**Actor:** Guest, Registered User, Moderator

**Preconditions:** None.

**Action Steps:** 

1. User types what he/she wants to search about and presses enter (click search, touches the button).
2. From the listed results user picks what she/he is interested in.

**Postconditions:**

* User found what he was looking for. 
![Sequence Diagram 3](https://github.com/bounswe/bounswe2017group11/raw/master/resources/sequence_diagrams/sequence3.png)

## Sequence Diagram 4
**Name:** Upload

**Actor:** Registered User

**Preconditions:** User must have an active account.

**Action Steps:** 

1. User clicks on "upload" button.
2. From the page that appears, user clicks "upload file from device" button.
3. User chooses a figure and clicks "ok".

**Postconditions:**

* User's figure is on the system now.
![Sequence Diagram 4](https://github.com/bounswe/bounswe2017group11/raw/master/resources/sequence_diagrams/sequence4.png)

## Sequence Diagram 8
**Name:** Report an Item & Check Report

**Actor:** Registered Users & Moderator

**Preconditions:** User must be logged into the system

**Action Steps:** 

1. User views the item he/she wants to report.  
2. User clicks the "Report the item" button in the page. 
3. System moderator gets notified. 
4. Moderator deletes the item.

**Postconditions:**

* System sends an email to the user to figure out the reason of reporting
* Moderator then decides whether or not removing the item.
* Moderator deletes item after decision.

![Sequence Diagram 8](https://github.com/bounswe/bounswe2017group11/raw/master/resources/sequence_diagrams/sequence8.png)

## Sequence Diagram 9
**Name:** Adding Comments

**Actor:** Registered Users

**Preconditions:** User must be logged into the system  

**Action Steps:** 

1. User opens the item page he/she wants to comment.  
2. User writes his/her comment on the comment bar. 
3. User clicks submit.

**Postconditions:**

* System updates the item page with users' comments.

![Sequence Diagram 9](https://github.com/bounswe/bounswe2017group11/raw/master/resources/sequence_diagrams/sequence9.png)

## Sequence Diagram 10
**Name:** Adding Annotations

**Actor:** Registered Users

**Preconditions:** User must be logged into the system  

**Action Steps:** 

1. User opens the item page he/she wants to add annotations.  
2. User clicks the annotations button to add annotations.
3. User clicks the image to add annotations on it.
4. User add his text/tags to define annotations.
5. User clicks submit.
 

**Postconditions:**

* System updates the item page with annotations.
* System updates the item image with blue dots that show the annotation's places.

![Sequence Diagram 10](https://github.com/bounswe/bounswe2017group11/raw/master/resources/sequence_diagrams/sequence10.png)


## Sequence Diagram 12

**Name:** Follow Discussion

**Actor:** Registered Users

**Preconditions:** User must be logged in to the system, system has already created a discussion

**Action Steps:**

1. User opens the discussion that he/she wants to follow.
2. User clicks the follow button.

**Post-conditions:**

* User gets an email when somethings changed on discussion.
* Followed discussion is added to followed discussion list
* Following user is added to followers list of followed discussion

![Sequence Diagram 12](https://github.com/bounswe/bounswe2017group11/raw/master/resources/sequence_diagrams/sequence12.png)

## Sequence Diagram 13
**Name:** Unfollow Discussion

**Actor:** Registered Users

**Preconditions:** User must be logged in to the system. User must be following the discussion he/she wants to unfollow.

**Action Steps:**

1. User opens the discussion that he/she wants to unfollow.
2. User clicks the unfollow button.

**Post-conditions:**

* Unfollowed discussion is removed from followed discussions list.
* Unfollowing user is removed from followers list of unfollowed discussion.

![Sequence Diagram 13](https://github.com/bounswe/bounswe2017group11/raw/master/resources/sequence_diagrams/sequence13.png)

## Sequence Diagram 15
**Name:** Take action on reported posts

**Actor:** Moderators

**Preconditions:** 

1. The post must have been checked by the moderator to determine if it is inappropriate.
2. The user must be logged in as Moderator.

**Action Steps:** 

1. Moderator views the post
2. Deletes the post if it is necessary, leaves it as it is otherwise.

**Postconditions:**

* Inappropriate posts are cleaned from the system.
* Reports are checked by the moderator.

![Sequence Diagram 15](https://github.com/bounswe/bounswe2017group11/raw/master/resources/sequence_diagrams/sequence15.png)

## Sequence Diagram 16
**Name:** Share an Item

**Actor:** Registered Users

**Preconditions:** User must be logged into the system  

**Action Steps:** 

1. User opens the item he/she wants to share.
2. User clicks the "Share" button.
3. Pop-up windows opens and share-supported platforms are shown.
4. User chooses one of the platforms that she/he wants to share the item on.
5. System creates an Url for the item and connects the API of the platform chosen.
  
**Postconditions:**

* System is capable of creating read-only Url for supported platforms.

![Sequence Diagram 16](https://github.com/bounswe/bounswe2017group11/raw/master/resources/sequence_diagrams/sequence16.png)

