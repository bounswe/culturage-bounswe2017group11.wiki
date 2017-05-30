![Use Case Diagram](https://github.com/bounswe/bounswe2017group11/blob/master/Use%20Case%20Diagram.png)

## Use Case 1
**Name:** Sign Up

**Actor:** Guests

**Preconditions:** User must have an email address.

**Action Steps:** 

1. Unregistered user clicks on "Sign Up Now" button, if he/she's on mobile.
2. User enters a valid username, an email address and a password and proceeds. 
3. User confirms his/her account via confirmation email sent by the system.

**Postconditions:**

* User is now a Registered User. 

## Use Case 2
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

## Use Case 3
**Name:** Search

**Actor:** Guest, Registered User, Moderator

**Preconditions:** None.

**Action Steps:** 

1. User types what he/she wants to search about and presses enter (click search, touches the button).
2. From the listed results user picks what she/he is interested in.

**Postconditions:**

* User found what he was looking for. 

## Use Case 4
**Name:** Upload

**Actor:** Registered User

**Preconditions:** User must have an active account.

**Action Steps:** 

1. User clicks on "upload" button.
2. From the page that appears, user clicks "upload file from device" button.
3. User chooses a figure and clicks "ok".

**Postconditions:**

* User's figure is on the system now.

## Use Case 5
**Name:** View Post

**Actor:** Guests, Registered Users, Moderators

**Preconditions:** None.

**Action Steps:** 

1. User finds the heritage items he/she interested in on the webpage or application. 
2. User reads, listens or watches about the selected heritage item. 

**Postconditions:**

* Guest, Registered User or Moderator is able to view the heritage item. 

## Use Case 6
**Name:** Edit Heritage Item

**Actor:** Registered Users and Moderators

**Preconditions:** Users must be logged in to the system.

**Action Steps:** 

1. User finds and opens the heritage item he/she wants to edit.  
2. User clicks the Edit button.
3. User clicks the Save button after making some modifications.   

**Postconditions:**

* System saves the last version of the heritage item to show it under revisions tab.
* System shows the updated version of heritage item.

## Use Case 7
**Name:** Rating an Item

**Actor:** Registered Users

**Preconditions:** User must be logged into the system

**Action Steps:** 

1. User views the item he/she wants to rate.  
2. User clicks one of 5 stars each corresponded with a number from 1 to 5. 
3. Rating of the item gets updated by the system. 

**Postconditions:**

* System shows the current rate of the item.

## Use Case 8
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




## Use Case 9
**Name:** Adding Comments

**Actor:** Registered Users

**Preconditions:** User must be logged into the system  

**Action Steps:** 

1. User opens the item page he/she wants to comment.  
2. User writes his/her comment on the comment bar. 
3. User clicks submit.

**Postconditions:**

* System updates the item page with users' comments.



## Use Case 10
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


## Use Case 11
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

##Use Case 12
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

##Use Case 13
**Name:** Unfollow Discussion

**Actor:** Registered Users

**Preconditions:**User must be logged in to the system. User must be following the discussion he/she wants to unfollow.

**Action Steps:**

1. User opens the discussion that he/she wants to unfollow.
2. User clicks the unfollow button.

**Post-conditions:**

* Unfollowed discussion is removed from followed discussions list.
* Unfollowing user is removed from followers list of unfollowed discussion.


## Use Case 14
**Name:** Check reported post

**Actor:** Moderators

**Preconditions:** The post must have been flagged by a registered user

**Action Steps:** 

1. Moderator is notified by the system when the user reports the post.
2. Moderator clicks the button to view the post.

**Postconditions:**

* Inappropriate posts are checked by the moderator.

## Use Case 15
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

## Use Case 16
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

## Use Case 17
**Name:** Editing the profile page

**Actor:** Registered Users

**Preconditions:** User must be logged into the system  
                * System has already created a profile page after a user signed up. 

**Action Steps:** 

1. User goes to his/her profile page.  
2. User clicks "Profile Settings" button to edit/update his/her profile information. 
3. Setting page opens and user edits his/her information.
4. User uploads a profile photo by clicking the "Upload Profile Photo" button.
5. User clicks "Save" button to save changes.
6. System gets notified and saves changes.
  
**Postconditions:**

* System records and shows the updated version of the profile page.
* System shows the profile photo in case the user uploads a photo.
* System shows a default image in case user doesn't uploads a photo.

