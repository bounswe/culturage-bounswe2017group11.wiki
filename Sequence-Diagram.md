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
![](https://raw.githubusercontent.com/bounswe/bounswe2017group11/master/Signup.png)

## Sequence Diagram 2
**Name:** Forget Password

**Actor:** Registered Users

**Preconditions:** User must have an active account.

**Action Steps:** 

1. User clicks on "Forgot Password?" button.
2. User enters the email address of his/her account.
3. User clicks on the link sent via a confirmation link.
4. User chooses a new password for his/her account.

**Postconditions:**

* User's password is updated. 
![](https://raw.githubusercontent.com/bounswe/bounswe2017group11/master/Forget%20Password.png)


## Sequence Diagram 8
**Name:** Report an Item

**Actor:** Registered Users

**Preconditions:** User must be logged into the system

**Action Steps:** 

1. User views the item he/she wants to report.  
2. User clicks the "Report the item" button in the page. 
3. System moderator gets notified. 

**Postconditions:**

* System sends an email to the user to figure out the reason of reporting
* Moderator then decides whether or not removing the item.

![](http://i.imgur.com/b0R7hlg.png)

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

![](http://i.imgur.com/W0IrG5N.png)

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

![](http://i.imgur.com/qviV86Q.png)

## Sequence Diagram 11
**Name:** Tag Heritage Item

**Actor:** Registered Users, Moderators

**Preconditions:** Person must be logged in to the system, system has already created a heritage page

**Action Steps:**

1. User opens the heritage item via website, plugin or mobile app.
2. User clicks the add tag button.
3. User writes name of the tag.
4. User clicks the save button.
5. Tag list of the heritage item updated by the system.

**Post-conditions:**

* System shows the updated tag list of the item.
![](http://i.imgur.com/BDQGwV2.png)

## Sequence Diagram 12
(the diagram is below the Sequence Diagram 13)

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

## Sequence Diagram 13
**Name:** Unfollow Discussion

**Actor:** Registered Users

**Preconditions:**User must be logged in to the system. User must be following the discussion he/she wants to unfollow.

**Action Steps:**

1. User opens the discussion that he/she wants to unfollow.
2. User clicks the unfollow button.

**Post-conditions:**

* Unfollowed discussion is removed from followed discussions list.
* Unfollowing user is removed from followers list of unfollowed discussion.

![Follow/Unfollow Discussion](https://github.com/bounswe/bounswe2017group11/blob/anilseyrek-web-mockup/Follow%20Discussion.jpg)

## Sequence Diagram 14
**Name:** Check reported post

**Actor:** Moderators

**Preconditions:** The post must have been flagged by a registered user

**Action Steps:** 

1. Moderator is notified by the system when the user reports the post.
2. Moderator clicks the button to view the post.

**Postconditions:**

* Inappropriate posts are checked by the moderator.

![Check reported](https://github.com/bounswe/bounswe2017group11/blob/anilseyrek-web-mockup/Check%20reported.jpg)

## Sequence Diagram 15
**Name:** Take action on reported posts

**Actor:** Moderators

**Preconditions:** The post must have been checked by the moderator to determine if it is inappropriate.

**Action Steps:** 
![](https://www.lucidchart.com/publicSegments/view/216b9a69-bf44-4e52-a65c-82d5b28a6958/image.jpeg)

## Sequence Diagram 16
**Name:** Share an Item

**Actor:** Registered Users

**Preconditions:** User must be logged into the system  

**Action Steps:** 

![](https://www.lucidchart.com/publicSegments/view/c9c81f26-a739-4df2-bd9c-fdfb48a3ebc4/image.jpeg)

## Sequence Diagram 17
**Name:** Editing the profile page

**Actor:** Registered Users

**Preconditions:** User must be logged into the system  
                * System has already created a profile page after a user signed up. 

**Action Steps:** 

![](https://www.lucidchart.com/publicSegments/view/eb2f6b15-5d71-4a0b-b98f-06e65fb27e20/image.jpeg)
