# Relational Database

## What is it?
A relational database is a database that has items which have relations with other items using their unique ID.

## Examples within our project
### User 'Liking' other users' profiles
When a user is visiting someone else's profile they can 'Like' that person by clicking a button. When pressed it sends the ID of the current profile being visited to the server and this ID is placed in the 'liked_profiles' array. Now this user item has a relation with the user item that has been liked, because a user can like multiple users and vice versa so this is a many-to-many relationship (N:N)

## Why use it?