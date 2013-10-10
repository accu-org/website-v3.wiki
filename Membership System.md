# Existing behaviour

* Subscription
    * ![Profile screen for an authenticated user, non-member](https://dl.dropboxusercontent.com/u/166167/ACCU-screenshots/authenticated_user_profile.png)
    * ![Subscription overview screen for an authenticated user, non-member](https://dl.dropboxusercontent.com/u/166167/ACCU-screenshots/authenticated_user_subscription_tab.png)
    * ![Subscription screen](https://dl.dropboxusercontent.com/u/166167/ACCU-screenshots/subscription_screen.png)
        * Subscription types are Full, Full Concession, Basic, Basic Concession and Corporate
        * "The ISDF fee helps UK Standards work through a fund to provide financial assistance to technical experts from the ACCU attending standardisation meetings."
        * "Voluntary donation to a fund that provides free subscriptions to those who are unable to pay through personal financial hardship or national currency restrictions (largely those in Eastern Europe and developing countries)"
    * The system sends an email to the user after successful subscription (text set by membership admin)
    * Worldpay sends an email to worldpay@accu.org with details of the transaction
    * The new user's expiration date is set to the `<end of the current month> + 1 year`
* Expiration
    * At six and three weeks to the expiration date, and if still not renewed, on the expiry date the system sends the user a reminder email (text set by membership admin)
    * On expiry the user moves to an internal 'grace' state, and stays there for some time (a month?)
    * When they leave the internal 'grace' state, they go to 'lapsed'
    * I don't think there's any behavioural difference between the members who are in grace or are lapsed
    * After some time (another couple of months), the system removes their membership info altogether (losing details of their membership number and past payments)
* Renewal
    * The user can renew during the last couple of months (ish?) of their membership. The renewal screen is very similar to the subscription screen, but is prepopulated
    * On successful payment:
        * the user's expiration date has one year added to it
        * worldpay sends an email to worldpay@accu.org with details of the transaction
        * the payment is recorded
        * details of the previous payment are lost
        * a receipt will show details of the most recent payment 
* Receipts
    * The member's profile has a link to a receipt: ![Subscription overview screen for a member](https://dl.dropboxusercontent.com/u/166167/ACCU-screenshots/member_subscription_tab.png)
    * The receipt: ![Receipt](https://dl.dropboxusercontent.com/u/166167/ACCU-screenshots/receipt.png)
* Admin by Membership Secretary
    * Users and Groups
        * ![User and Group Page](https://dl.dropboxusercontent.com/u/166167/ACCU-screenshots/user_and_group_admin.png)
        * 3 highlighted areas are all I've ever used:
            * Search by username, which populates the list
            * Add Group/User which takes you to a form: ![New user form](https://dl.dropboxusercontent.com/u/166167/ACCU-screenshots/new_user.png)
            * Edit action icons which take you to an edit page: ![User edit form](https://dl.dropboxusercontent.com/u/166167/ACCU-screenshots/edit_user.png)
    * Reports:  
        The website report tab has only 3 features that I currently use: the Manage Members/Manage Subs screen, the Mailing Labels for Journals report and the Journal Count report.
        ![Reports screen](https://dl.dropboxusercontent.com/u/166167/ACCU-screenshots/reports.png)
        * Journal Count  
             No screenshot as it's broken at the moment. It basically calculates the number of CVus needed as `number of individual members + 5 * number of corporates + the extras requested (always 30)`. The number of Overloads is effectively `number of CVus - number of Basic members`.
        * Mailing Labels for Journals  
             Produces a .csv for download of format: 
`"FirstLine","SecondLine","forename1","surname1","address1","address2","address3","town","county","country","postcode","Zone Name","PackingInfo"`  
`"ACCU","Membership No 00000i expires 31/12/2014","Any N","Other","12 Acacia Ave","","","BRISTOL","","United Kingdon","AA1 1AA","UK","CVu + Overload"``
        * Member counts
        * Donation status
        * Notification of each payment
    * Manage Members/Manage Subs/Crud for member's info
        * Find by member id
        * Find by member surname
    * Crud for automated message text
    * Crud for subscription types
* Management of mailing lists

# Improvement Ideas

* Admin by Membership Secretary
    * Better entry for standing order payments
        * Not error-prone editing of several fields
        * Generate a receipt automatically
    * Know how membership has changed with time
        * e.g. (though there are probably other, better ways)
            * Record all payments made, not only the last
            * When members are deleted, we remove their personal info but retain an anonymized record of membership
    
    * Grab a CSV for a member's mailing info, so I can print a mailing label
    * Manage member's username and email on the same screen as their mailing and subscription info
* Have staff of corporate members with separate credentials
* Permit joint/group membership (a generalization of corporate?)
* Permit credit-card payments of ad-hoc amounts
* Let users see all receipts, not just their last