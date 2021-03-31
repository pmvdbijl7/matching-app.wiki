# Filter profiles
When a user has logged or signed in to Matchflix, the user will see all the other profiles that he can match with. We found it necessary to keep the user's choices organized. A great way to do this, is to build a filter in the app. The filter that we build is based on gender preferences.

## How did we implement this?
We added a dropdown list with the relevant filter topics in the page where all user profiles are shown. The next step was to collect the right value that was selected in the dropdown list. This is done with ``` POST```. 

## User experience
This is what the user sees on the homepage, all profiles that are registered on Matchflix. 

![Knipsel](https://user-images.githubusercontent.com/74137185/113136439-a8e4a700-9223-11eb-8a0d-6d8d3819ef81.JPG)


The user can filter these profiles by gender. So that the user can eliminate profiles that the user isn't interested in.

![Naamloos](https://user-images.githubusercontent.com/74137185/113137220-899a4980-9224-11eb-91e0-b79c4e743e06.jpg)
![Naam2loos](https://user-images.githubusercontent.com/74137185/113137235-8e5efd80-9224-11eb-900c-99dd5870b165.jpg)

If the user wants to see the list with all the profiles again, the refresh button on the top left corner can be activated. The filter will be removed with this action.





