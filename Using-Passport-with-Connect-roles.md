Passport provides the Authentication layer necessary to find out WHO we're dealing with, but it doesn't offer an Authorization layer to determine if that person has the right to access a given resource.

[Connect-roles](https://github.com/ForbesLindesay/connect-roles) offers such functionality, but you need to configure Passport for the two to play nice together.

## The issue

Both libraries define a property on the req object named "user" by default, thus causing unwanted interaction.

## Passport options

Fortunately, Passport allows you to change the name of that property through an option passed to passport.initialize():

    app.use(passport.initialize({ userProperty: 'currentUser' }));

This change is transparent to the end user becuase this property is used internally by Passport, but if you should need to access it, you will now need to use the custom property name:

    var u = req.currentUser;

instead of

    var u = req.user;