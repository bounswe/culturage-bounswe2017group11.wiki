# Requirements List
## **1. Functional Requirements**
 * 1.1 User Requirements 
     
  * 1.1.1 Unregistered Users
    * 1.1.1.1 Unregistered users shall be able to register to the system.  
      * 1.1.1.1.1 Registration form contains mandatory fields which are `username`, `password` and `e-mail address`.
      * 1.1.1.1.2 Registration form contains non-mandatory fields which are `real name`, `birthday` and `location`.
      * 1.1.1.1.3 Registration shall be done via facebook accounts authentication as well.
    * 1.1.1.2 Unregistered users shall be able to search and view the heritage items.    
    * 1.1.1.3 Unregistered users shall be able to share the heritage items and give reference to them.
        
   * 1.1.2 Registered Users
      * 1.1.2.1 Registered users shall login to the system via their registered email address/username and password.    
      * 1.1.2.2 Registered users shall have a profile page which includes username, name, surname, date of birth, user photo, followed heritage items, email address, information about himself/herself, and privacy options. 
      * 1.1.2.3 Registered users shall be able to edit their profile page.
      * 1.1.2.4 Registered users shall be able to reset their password and email.
      * 1.1.2.5 Registered users shall be able to add a new heritage item.
        * 1.1.2.5.1 Registered users shall be able to add title of the heritage item.
        * 1.1.2.5.1 Registered users shall be able to add text.
        * 1.1.2.5.2 Registered users shall be able to add image.
        * 1.1.2.5.3 Registered users shall be able to add audio.
        * 1.1.2.5.4 Registered users shall be able to add video.
      * 1.1.2.6 Registered users shall be able to rate and verify the heritage items.  
      * 1.1.2.7 Registered users shall be able to search and view the heritage items.
      * 1.1.2.8 Registered users shall be able to share the heritage items and give reference to them.     
      * 1.1.2.9 Registered users shall be able to add annotations to the heritage items.  
      * 1.1.2.10 Registered users shall be able to enable or disable discussion forum option.  
      * 1.1.2.11 Registered users shall be able to add several tags to heritage items.    
      * 1.1.2.12 Registered users shall be able to see the last contributor and information of the heritage item.   
      * 1.1.2.13 Registered users shall be able to follow other registered users.   

    * 1.1.3 Admins and Moderators
      * 1.1.3.1 Admins/Moderators shall be able to manage user permissions. 
        * 1.1.3.1.1 Admins/Moderators shall be able to give admin/moderator permissions to registered users.(Registered user shall be able to become admin/moderator with authorization of an admin/moderator.)
      * 1.1.3.2 Admins/Moderators shall be able to review and manage heritage items and annotations if needed. 
        * 1.1.3.2.1 Admins/Moderators shall be able to rate the items' pages.
        * 1.1.3.2.2 Admins/Moderators shall be able to delete the heritage items and annotations.     
       
    * 1.1.4 Search Requirements
      * 1.1.4.1 Users shall be able to search heritage items with their names.  
      * 1.1.4.2 Users shall be able to search heritage items with their annotations.  
      * 1.1.4.3 Users shall be able to search heritage items with their creation dates.  
      * 1.1.4.4 Users shall be able to search heritage items with tags.  
      * 1.1.4.5 Users shall be able to search heritage items with their context.  
      * 1.1.4.6 Users shall be able to search heritage items with their description.
      * 1.1.4.7 Users shall be able to search heritage items with their creators' usernames. 
      * 1.1.4.8 Users shall be able to search heritage items with their real historical date.
      * 1.1.4.9 Users shall be able to search heritage items with their location.

    * 1.1.5 Homepage Requirements
        * 1.1.5.1 User should be able to see relevant heritage items in home page and if he/she is registered he/she should be able to add new items in homepage. 
        * 1.1.5.2 Search Bar: User should be able to search heritage items' by using this toolbar.
        * 1.1.5.3 Hot topics: User should be able to see popular heritage items in this area.
        * 1.1.5.4 Hot topics: User should be able to see newly added heritage items in this area.
        * 1.1.5.5 Recommended items: User should be able to see heritage items' recommendations. It shows the similar items based on search made by the user.

    * 1.2 System Requirements 
      * 1.2.1 Heritage Items Requirements
        * 1.2.1.1 Mandatory Requirements
          * 1.2.1.1.1 Title which is the name of the item shall be mandatory requirement.
          * 1.2.1.1.2 Annotation, which can be text or tags, shall be mandatory requirement.
          * 1.2.1.1.3 Discussion forum which can be used for both comments and question/answers shall be mandatory requirement. 
        * 1.2.1.2 Non-mandatory Requirements
          * 1.2.1.2.1 Description which gives brief information about the item shall not be mandatory.
          * 1.2.1.2.2 Meta data which has at least 1, at most 10 semantic tags shall be non-mandatory.
          * 1.2.1.2.3 Geographical references which state location information about the item shall be non-mandatory.
          * 1.2.1.2.4 Rating/Ranking information collected from the application analytics shall not be mandatory. 
      * 1.2.2 Recommendation
        * 1.2.2.1 Recommendations of other heritage items shall be done based on user's location.
        * 1.2.2.2 Recommendations of other heritage items shall be done based on the heritage items user has added before.
        * 1.2.2.3 Recommendations of other heritage items shall be done based on user's rating on heritage items.        
            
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