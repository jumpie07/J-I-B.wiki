# Documentation of all Commands

## 1. Rule System

Command | Parameters | Description
------- | ------ | -----------
**/rules** |     | Sends the current rules of the server. If no rules or a description is specified, an error message is sent. To set a rule use `/add_rule` or to set a description use `/set_rule_description`.
**/add_rule** | `title`<br> `content` | Adds a rule to the server. The title should match the name of the rule, for example *Profile*. Content describes the rule in the example *Profile* could stand for example *Avatar and name must not contain insults*.
**/remove_rule** | `title` | Removes a rule from the server. The title is the name of the rule that you specified when creating the rule (💡Tip: use `/rules` to see the current rules with their titles).
**/add_rule_description** | `content` | Allows adding a description to rules. For example, a description can explain what will happen if the rules are not followed. If a description has already been set, it will be overwritten.
**/remove_rule_description** |  | Removes the current description of the rules. If none is set, only an info is sent.


**Here is a possible example with labeling of the elements:**

![Bildschirmfoto_2022-08-30_21-09-20](https://user-images.githubusercontent.com/98593245/188198838-2f48a5bd-78cc-4634-b785-483125765381.png)

Command | Parameters | Description
------- | ------ | -----------
**/set_rule_role** | `role` | Allows you to specify a role as a "member role". This means a role that members can get if they accept the rules. To enable accepting rules, you must add an accept button to the rule message via `/add_rule_accept_button`.
**/add_rule_accept_button** | `msg_id` | If you have set a "member role" with `/set_rule_role`, you can add a button to a message that contains the rules, which allows members to accept these rules. Then when someone clicks the button, they get the role you set. The message must have been sent by the bot itself, as it can only add buttons to its own messages. To get the ID of the message, make sure you have User Settings > Advanced > Developer Mode enabled, then you can right-click on the message and copy the ID.

**Image example of the Rule Accept button system:**

- First get ID:

![b1](https://user-images.githubusercontent.com/98593245/188242923-350fdd08-2a41-4c71-a50f-b96cab421df4.png)

- After that, if you have defined a "member role" and executed the command to add the button it looks like this:

![b2](https://user-images.githubusercontent.com/98593245/188243029-1eb233d1-8832-49dd-8908-ebcd9f910e46.png)

## 2. General organization commands

Command | Parameters | Description
------- | ------ | -----------
**/kick** | `user` | Kicks the given user from the server
**/ban** | `user` `*reason*` | Bans the specified user from the server. A reason is **optional**, but recommended, because then the members know the reason and can change their behavior or learn from their mistakes.
**/unban** | `user` | Removes ban from given user. If user isn't banned, nothing happens.
**/warn** | `user` `*reason*` | Warns a specific user with an optional reason. The warning message is sent to the channel from which the command was executed. The bot also stores and displays the total number of warnings of the user in the message.
**/msg_delete** | `*count*` | Delete last *count* messages in the channel. If count is not given it deletes the last message. If count is a invalid number, like 0 or lower, it will sends an error.
**/add_role** | `user` `role` | Adds the given role to the user. If given role has a higher warranty as bot has, it´s not possible to add the role to the user. If user already has the role, nothing happens.
**/remove_role** | `user` `role` | Removes the given role from the user. If given role has a higher warranty as bot has, it´s not possible to remove the role from the user. If user has not had the role, nothing happens.

## 3. Standard application commands for normally authorized server members

Command | Parameters | Description
------- | ------ | -----------
**/help** |  | Gives a multi-page list of commands with a short description of the effect and parameters (similar to this wiki page but less extensive). A link to this wiki is therefore also implemented in /help.
**/meme** |  | Sends Sends a random meme to the channel. NSWF memes are automatically filtered out. [https://meme-api.herokuapp.com/gimme](https://meme-api.herokuapp.com/gimme) is used as the source.

---

Last status: 03.10.2022

In case of questions or problems you can contact the following contacts:

**Discord:
- Ice Warrior#0001 
      * jumpie07#5059