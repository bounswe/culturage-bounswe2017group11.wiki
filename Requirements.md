# Requirements List
## **1. Functional Requirements**
 * 1.1 User Requirements 
     
  * 1.1.1 Unregistered Users
    * 1.1.1.1 Unregistered users shall be able to register to the system.  
      * 1.1.1.1.1 Registration form contains mandatory fields which are `username`, `password` and `e-mail address`.
      * 1.1.1.1.2 Registration form contains non-mandatory fields which are `real name`, `birthday` and `location`.
      * 1.1.1.1.3 Registration shall be done via social media accounts authentication as well.
    * 1.1.1.2 Unregistered users shall be able to search and view the heritage items.
    * 1.1.1.3 Unregistered users shall be able to share the heritage items and give reference to them.
    * 1.1.1.4 Unregistered users shall be able to search heritage items.
      * 1.1.1.4.1 Unregistered users shall be able to search heritage items with their names.  
      * 1.1.1.4.2 Unregistered users shall be able to search heritage items with their annotations.  
      * 1.1.1.4.3 Unregistered users shall be able to search heritage items with their creation dates.  
      * 1.1.1.4.4 Unregistered users shall be able to search heritage items with tags.  
      * 1.1.1.4.5 Unregistered users shall be able to search heritage items with their context.  
      * 1.1.1.4.6 Unregistered users shall be able to search heritage items with their description.       

   * 1.1.2 Registered Users
      * 1.1.2.1 Registered users shall login to the system via their registered email address/username and password.    
      * 1.1.2.2 Registered users shall have a profile page. 
      * 1.1.2.3 Registered users shall be able to edit their profile page.
      * 1.1.2.4 Registered users shall be able to reset their password and email.
      * 1.1.2.5 Registered users shall be able to add a new heritage item.
        * 1.1.2.5.1 Registered users shall be able to add text.
        * 1.1.2.5.2 Registered users shall be able to add image.
        * 1.1.2.5.3 Registered users shall be able to add audio.
        * 1.1.2.5.4 Registered users shall be able to add video.
      * 1.1.2.6 Registered users shall be able to follow other registered users' discussion and contribution to the items.
      * 1.1.2.7 Registered users shall be able to rate and verify the heritage items.  
      * 1.1.2.8 Registered users shall be able to search and view the heritage items.
      * 1.1.2.9 Registered users shall be able to share the heritage items and give reference to them.     
      * 1.1.2.10 Registered users shall be able to add annotations to the heritage items.  
      * 1.1.2.11 Registered users shall be able to enable or disable discussion forum option.  
      * 1.1.2.12 Registered users shall be able to add tag(s) to heritage items.  
        * 1.1.2.12.1 Registered users shall be able to add more than one tags to an heritage item.  
        * 1.1.2.12.2 Registered users shall be able to add tags to heritage items through the web site.  
        * 1.1.2.12.3 Registered users shall be able to add tags to heritage items via the plug-in.  
        * 1.1.2.12.4 Registered users shall be able to add tags to heritage items through the mobile app.  
        * 1.1.2.12.2 Registered users shall be able to add tags to heritage items through the web site.
      * 1.1.2.13 Registered users shall be able to see the last contributor and information of the heritage item.   

    * 1.1.3 Admins and Moderators
      * 1.1.3.1 Admins/Moderators shall be able to manage user permissions. 
        * 1.1.3.1.1 Admins/Moderators shall be able to give admin/moderator permissions to registered users.(Registered user shall be able to become admin/moderator with authorization of an admin/moderator.)
      * 1.1.3.2 Admins/Moderators shall be able to review and manage heritage items and annotations if needed. 
        * 1.1.3.2.1 Admins/Moderators shall be able to rate the items' pages.
        * 1.1.3.2.2 Admins/Moderators shall be able to delete the heritage items and annotations. 
        * 1.1.3.2.3 Admins/Moderators shall be able to lock the heritage items and annotations.      
 
       
    * 1.2 System Requirements 
      * 1.2.1 Heritage Items
        * 1.2.1.1 Heritage Items Mandatory Requirements
          * 1.2.1.1.1 Title which is the name of the item
          * 1.2.1.1.2 Annotation which can be text or tags
          * 1.2.1.1.3 Discussion forum which can be used for both comments and question/answers 
        * 1.2.1.2 Heritage Items Non-mandatory Requirements
          * 1.2.1.2.1 Description which gives brief information about the item
          * 1.2.1.2.2 Meta data which has at least 1, at most 10 semantic tags
          * 1.2.1.2.3 Geographical references which state location information about the item
          * 1.2.1.2.4 Rating/Ranking information collected from the application analytics  
      * 1.2.2 Recommendation
        * 1.2.2.1 Recommendations of other heritage items shall be done related to past searches of registered users.
        * 1.2.2.2 Recommendations of other heritage items shall be done based on user's location.
        * 1.2.2.3 Recommendations of other heritage items shall be done based on the heritage items user has added before.
        * 1.2.2.4 Recommendations of other heritage items shall be done based on user's specified interests areas.
      * 1.2.3 Search Requirements
        * 1.2.3.1 Username: User should be able to search heritage items in order to creators' usernames.
        * 1.2.3.2 Post: User should be able to search heritage items' contents.
        * 1.2.3.3 Date: User should be able to search heritage items' by the date of sending the post on the website or their real historical date.
        * 1.2.3.4 Location: User should be able to search heritage items' by region.
        * 1.2.3.5 Tags: User should be able to search heritage items' by their tags.
        * 1.2.3.6 Semantic similarity: User should be able to see results in order to query and post contents similarity.
      * 1.2.4 Homepage Requirements
        If user signed up,
        * 1.2.4.1 Profile area: Users info holds in this area. Username, mini profile photo, and other informations are here.
        If not,
        * 1.2.4.1 Signup/login area: Registered user shall be able to login in this area, or the unregistered user shall be able to signup.
        * 1.2.4.2 Search Bar: User should be able to search heritage items' by using this toolbar.
        * 1.2.4.3 Hot topics: User should be able to see newly added and popular heritage items in this area.
        * 1.2.4.4 Recommended items: User should be able to see heritage items' recommendations. It shows the similar items based on search made by the user.
            
## **2.  Non-Functional Requirements**
  * 2.1 Reliability
      * 2.1.1 System shall backup the database every day to another computer in less congested hours.
  * 2.2 Accessibility
      * 2.2.1 System shall recover itself in at most 2 hours in case of a crash. 
      * 2.2.2 Pages shall be able to be loaded in less than 1 second. Even where there is system update, the loading of the page shall take less than 2 seconds.
  * 2.3 Privacy
      * 2.3.1 User's location information shall not be shared with third parties.
  * 2.4 Security
      * 2.4.1 The user's passwords shall be at least 8 characters and contain at least one number and one letter.
      * 2.4.2 The passwords shall be encrypted using MD5 protocol.
      * 2.4.3 The system shall be able to detect robots trying to reach the website and prompts a captcha in that case.

# Glossary
* **Unregistered user:** A person who anonymously viewing and searching heritages, but can't editing.
* **Registered user:** A person who has an account. He/She has more privileges on the system.
* **Admin/Moderator:** A person who can manage other users sharing and heritages on the system.
* **Heritage item:** An article that has cultural value.
* **Recommendation:** Suggestion related heritages to the user.