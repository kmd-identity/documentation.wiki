This is a list of known issues with KMD Identity and OpenID integration:

- KMD Identity does not redirect a user, after a successful logout, to the post_logout_redirect_uri specified in the query string during log-out. The user is instead presented with a "You have successfully signed out." page.
  - This is an issue in AD FS 2019 and earlier. Microsoft has fixed the issue in AD FS 2022. Microsoft has confirmed they are working on a patch to fix the issue on AD FS 2019.