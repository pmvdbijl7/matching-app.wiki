Deploying your application to a service like Heroku is for one really cool because you can show what you made to anyone. It is also useful for testing the application. It allows you to access the latest version of your app on any device without installing anything.

## Heroku

I chose Heroku for this project because I have worked with it before. It's relatively simple to deploy something to this platform. Heroku has really clear documentation on their website. If the documentation leaves you puzzeled there are a ton of video's showing you exactly how to deploy your application.

## Deploying to Heroku

In order to get your application on Heroku's server you'll have to install a few things.
_NB: this guide is for macOS if you're a windows user use [this link](https://devcenter.heroku.com/articles/getting-started-with-nodejs?singlepage=true) instead_

- Step one is to create a Heroku account
- You'll need [homebrew](https://brew.sh/) to install through the CLI
- Next you can use homebrew to install heroku using the following command:

```bash
$ brew install heroku/brew/heroku
```

- Now we will switch to the Heroku GUI on heroku.com, navigate to the dashboard an click new
  <img src="./resources/heroku1.png" alt="Heroku Dashboard" witdh="1000px">

- Fill in the name and choose your region and click create app
  <img src="./resources/heroku2.png" alt="Create your app page" witdh="1000px">

- Go to your project in the terminal and execute the following commands:

```bash
$ git add .
$ git commit -am "make it better"
$ git push heroku master
```
