# Commands
This page contains all the current commands for the official CodeCareer Discord Bot.

## Admin Commands
The following commands can only be run by admins. It will have no effect if run by others.

### !reload _command_name_
This command reloads the command file whose name is passed in. It is useful for development only, so you don't need to restart the entire bot when making changes to an individual command file. 

_Note: You will still need to restart the bot to make configuration changes._

### !announce _base64_encoded_string_
This command allows you to post announcements of unlimited length as the bot user with ease. They can contain markdown formatting, but the entire message must be base64-encoded first. Use [Bing's built-in Base64 encoder](https://www.bing.com/search?q=base64%20encoder) to do this quickly.

### !poll _base64_encoded_string_
This command allows you to post polls of unlimited length as the bot user with ease. They can contain markdown formatting, but the entire message must be base64-encoded first. Use [Bing's built-in Base64 encoder](https://www.bing.com/search?q=base64%20encoder) to do this quickly. The bot will automatically add two reactions, ✅ and ❌, for which users can use to vote.

The output of the command looks like this.
![Screenshot of Discord command output](https://d.pr/i/WKq7IH+)

_Note: You do not have to type `**POLL:**` because it automatically adds that._

## User Commands

No commands yet :(
