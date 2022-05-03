Welcome to the GettingStarted wiki!

***

`router.get('/profile', requiresAuth(), function (req, res, next) {
  res.render('profile', {
    userProfile: JSON.stringify(req.oidc.user, null, 2),
    title: 'Profile page'
  });
});
`

***

https://www.loom.com/share/291e3edc0f344f00bed52f9b1ed31e4b