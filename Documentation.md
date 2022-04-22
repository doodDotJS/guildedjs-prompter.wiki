# .message(**String** _channelId_, **Object** _options_)
### The available _options_ are:
```js
{
  question: "", // Default: "Yes or No?" | String. Self-explanatory
  userId: "", // Default: undefined | String. The userId of the user that should respond. If undefined, accept a response from anyone.
  timeout: 0,  // Default: 30000 | Number. How long the user has to answer in milliseconds.
  max: 1, // Default: 1 | Number. Maximum amount of responses allowed.
  deleteOnResponse: false // Default: false | Boolean. Delete the question prompt on response.
}
```
### Returns: `Promise.<GuildedJS Message Object>`