# Existing behaviour

* Subscription
    * ![Profile screen for an authenticated user, non-member](https://dl.dropboxusercontent.com/u/166167/ACCU-screenshots/authenticated_user_profile.png)
    * ![Subscription overview screen for an authenticated user, non-member](https://dl.dropboxusercontent.com/u/166167/ACCU-screenshots/authenticated_user_subscription_tab.png)
    * ![Subscription screen](https://dl.dropboxusercontent.com/u/166167/ACCU-screenshots/subscription_screen.png)
        * Subscription types are Full, Full Concession, Basic, Basic Concession and Corporate
        * "The ISDF fee helps UK Standards work through a fund to provide financial assistance to technical experts from the ACCU attending standardisation meetings."
        * "Voluntary donation to a fund that provides free subscriptions to those who are unable to pay through personal financial hardship or national currency restrictions (largely those in Eastern Europe and developing countries)"
* Expiration
* Renewal
* Receipts
* Admin by Membership Secretary
    * Reports
        * Journal Numbers
        * Journal Addresses
        * Member counts
        * Donation status
        * Notification of each payment
    * Crud for member's info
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