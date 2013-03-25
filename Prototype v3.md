Grow a website prototype
========================

We're fortunate, that Tim Pushman already had a Drupal 7 installation handy as the result of Hubert Matthews prototyping work done in 2011. It's now accessible under <http://prototype.accu.org/>.

This offers a great way to gain several insights into crafting a new website:
* What do -possibly new- visitors face when they visit the website: the look and feel?
* How is the information organised?
* How can we configure Drupal to do want we want: the techniques?
* more?

Being a prototype, we don't have to feel held back because "things must be right". We're here to gain insights.

There are many possible paths through the many subjects to work on, this just happens to be the one chosen.

Note: Administrative changes to the site configuration such as folder permissions are collected at the [bottom](#Administrative changes).

Theme
-----
24 March 2013

I like to start by changing the theme to something that:
* makes it easier to imagine we're visiting a real website,
* lets us experience a responsive design.

Note that this does't have to be indicative for the website's eventual theme.

The theme is [Premium Responsive](http://drupal.org/project/responsive).

>Home � Administration � Appearance: Install new theme
>
>Install from a URL: http://ftp.drupal.org/files/projects/responsive-7.x-1.6.tar.gz

However this is not how we'll go about. Instead we'll use SSH access and [drush](http://drush.ws/) to configure the site.

Administrative changes
----------------------

* 24 March 2013 - Make folder `sites/default/files` writable; make file `sites/default/settings.php` non-writable.
* 25 March 2013 - Got SSH access to the server, to use [drush](http://drush.ws/) for configuring.
