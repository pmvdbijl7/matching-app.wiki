## Create an Account

On the login page there is an option to **Sign up** if the user hasn't already made an account. From there they can first fill a form just to create an account, after that the user is asked to login with the credentials they gave while creating an account.

The function in the authController used for the client's GET request to send the page:
```js
// Get Register Page
const registerGet = (req, res) => {
        res.render('pages/auth/register', { title: 'Create an Account' });
};
```

The function in the authController used for the client's POST request to save the form data in the database:
```js
// Register New User
const registerPost = async (req, res) => {
	// Validate Register Data
	const { error } = registerValidation(req.body);
	if (error) return res.status(400).send(error.details[0].message);

	// Hash Password
	const salt = await bcrypt.genSalt(10);
	const hashedPassword = await bcrypt.hash(req.body.password, salt);

	// Create New User
	const user = new User({
		name: req.body.name,
		email: req.body.email,
		password: hashedPassword,
	});

	user.save()
		.then((user) => {
			// Redirect to Home
			res.redirect('/signin');
		})
		.catch((err) => {
			res.send(err.message);
		});
};
```

![Form for creating an account](https://github.com/pmvdbijl7/matching-app/wiki/resources/create-account.png)

## Create a Profile

When the user is logged in for the first time and the profile data hasn't been added to the database they will be directed to the page were you can enter profile data, like your birthdate or residence.

[]The function in the authController used for the client's GET request to send the page:
```js
// Get Register Page
const registerGet = (req, res) => {
    res.render('pages/auth/register', { title: 'Create an Account' });
};
```

![Form for creating an account](https://github.com/pmvdbijl7/matching-app/wiki/resources/create-profile.png)

## Read other profile(s)
![Reading profiles from database into the application](https://github.com/pmvdbijl7/matching-app/wiki/resources/read-accounts.png)

## Update a Profile
![Form for updating account and profile details](https://github.com/pmvdbijl7/matching-app/wiki/resources/edit-account.png)

## Delete an Account
![Form for delete an account](https://github.com/pmvdbijl7/matching-app/wiki/resources/delete-account.png)