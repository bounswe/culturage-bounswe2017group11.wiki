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

   * 1.1.2 Registered Users
     * 1.1.2.1 Registered users shall login to the system via their registered email address/username and password.    
     * 1.1.2.2 Registered users shall have a profile page. 
     * 1.1.2.3 Registered users shall be able to edit their profile page.
     * 1.1.2.4 Registered users shall be able to reset their password and email.
     * 1.1.2.5 Registered users shall be able to add a new heritage item.
     * 1.1.2.6 Registered users shall be able to follow other registered users' discussion and contribution to the items.
     * 1.1.2.7 Registered users shall be able to rate and verify the heritage items.  
     * 1.1.2.8 Registered users shall be able to search and view the heritage items.
     * 1.1.2.9 Registered users shall be able to share the heritage items and give reference to them.     
     * 1.1.2.10 Registered users shall be able to add annotations to the heritage items.  
   
   * 1.1.3 Admins and Moderators
     * 1.1.3.1 Admins/Moderators shall be able to manage user permissions. 
     * 1.1.3.2 Admins/Moderators shall be able to review and manage heritage items and annotations if needed. 
       * 1.1.3.2.1 Admins/Moderators shall be able to rate the items' pages.
       * 1.1.3.2.2 Admins/Moderators shall be able to delete the heritage items and annotations. 
       * 1.1.3.2.3 Admins/Moderators shall be able to lock the heritage items and annotations.      
 
       
   * 1.2 System Requirements 
     * 1.2.1 Heritage Items
       * 1.2.1.1 Heritage Items Mandatory Requirements
         * 1.2.1.1.1 Title which is the name of the item
         * 1.2.1.1.2 Description which gives brief information about the item
         * 1.2.1.1.3 Meta data which has at least 1, at most 10 semantic tags
         * 1.2.1.1.1 Title
         * 1.2.1.1.1 Title
         * 1.2.1.1.1 Title

  * **1.4.Heritage Items should have**
     1. Description
     2. Media which support
        * Text
        * Image
        * Audio
        * Video
     3. Annotation should support different format
        * Meta Info
        * Version-Elaboration
        * Geographical References
        * Question/Answer Section
        * isLocked
        * Rating

## **2. Technical Requirements**
  * 2.1 Properties
    * 2.1.1 Search
      * 2.1.1.1 Application shall support searching heritage items with their names.
      * 2.1.1.2 Application shall support searching heritage items with their annotations.
      * 2.1.1.3 Application shall support searching heritage items with their creation dates.
      * 2.1.1.3 Application shall support searching heritage items with hashtags.
      * 2.1.1.3 Application shall support searching heritage items with their context.
      * 2.1.1.3 Application shall support searching heritage items with their description.
    * 2.1.2 Recommendation
      * 2.1.2.1 Application shall recommend other heritage items related to past searches of registered users.
      * 2.1.2.2 Application shall recommend other heritage items based on user's location.
      * 2.1.2.3 Application shall recommend other heritage items based on the heritage items user has added before.
      * 2.1.2.4 Application shall recommend other heritage items based on user's specified interests areas.
  * 2.2 Reliability
      * 2.2.1 System shall backup the database everyday to another computer in less congested hours.
  * 2.3 Accessibility
      * 2.3.1 System shall be up all the time. 
      * 2.3.2 Pages shall be able to be loaded in less than 1 second. Even where there is system update, the loading of the page shall take less than 2 seconds.
    
  * 2.4 Privacy
      * 2.4.1 User's location information shall not be shared with third parties.
  * 2.5 Security
      * 2.5.1 The user's passwords shall be at least 8 characters and contain at least one number and one letter.
      * 2.5.2 The passwords shall be encrypted using MD5 protocol.
      * 2.5.3 The system shall be able to detect robots trying to reach the website and prompts a captcha in that case.

### **2. Technical Requirements**
  * **2.1.Application should support**
     1. Search
     2. Recommendation
     3. Advanced Search
     4. User Activities
     5. Store & Retrieve
  * **2.2.Server/Back-end should handle**
     1. Store & Retrieve by API
  * **2.3.Plugin(Firefox) should handle**
     1. Search
     2. User Activities stated in registered user section