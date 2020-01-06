Components structure:
* Root
  * App
    * NavBar
    * (main component goes here)
    * Footer

The following routes, defined in App, will render components between NavBar and Footer.
* /
  * VideoIndex
    * VideoIndexItem
* /login
  * SessionForm
* /signup
  * SessionForm
* /users/:user_id
  * VideoIndex
    * VideoIndexItem
  * SubscriberIndex
  * ChannelIndex
* /videos/:video_id
  * VideoShow
    * LikeIndex
    * CommentIndex
* /videos/:video_id/edit
  * VideoForm
* /videos/new
  * VideoForm