<p align="center" text-align="center">
<img src="./resources/EJS.png" alt="Embedded JavaScript templating logo" witdh="1000px">

Image source: [EJS](https://ejs.co/)

</p>

For our project, Matchflix, we all agreed on using EJS as our templating engine. This decision was based upon our knowledge of said templating engine because we had all used it in our individual assignments. It uses code very similar to HTML which makes it very easy to use. To implement dynamic data you simply give the res.render the data you want to load into the page. Usually it looks something like this:

```JS
  res.render('/home', {data: data, user, movies});
```

This will send the user and movie data tot the given template. To use this data in the template you create an EJS file and add the data.

```HTML
<p class="profile">
  Hello my name is: <%= user.name%>
  And my favorite movie is: <%= user.favoritemovie%>
</p>
```

Within EJS we have the ability to write JavaScript. For example, we want to load multiple users into a homepage. To do this you simply write a For loop to show all the users in the database.

```HTML
<% for(i=0; i < users.length; i++){ %>
	<section class="account-item">
		<a href="/user/<%= users[i]._id; %>">
			<% if (users[i].picture){ %>
				<img src="<%= users[i].picture %>" alt="profile picture of <%= users[i].name; %>">
					<% } else { %>
						<span class="material-icons">account_circle</span>
					<% } %>
          <% } %>
```
