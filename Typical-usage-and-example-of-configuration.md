# Typical usage and example of configuration

TMajesty supports a wide type of configuration that it should satisfy every kind of needed. 
This is the basic mode of translation that you will be able to mix according to your needs:

* [Flag translation](/maxgb-dev/tmajesty_wiki/wiki/Typical-usage-and-example-of-configuration#flag-translation)
* Auto-Translation at user level (server wide)
* Auto-Translation at role level (server wide)
* Auto-Translation at Channel level
* Synched Channels auto-translation
* Clusters Channels auto-translation
* Natural Language translation

## Flag translation

This is the most common used function in a translation bot. This is based on the reaction by a member to a message. Just to react to a message that we want to translate with Flag Nation and TMajesty interact responding with a new message that contains the translation of original message content in the Flag Nation language. 

Let's see an example:
<p align="left">
<img width="35%" height="35%" src="https://tmajesty.xyz/img/flag_simple.png" style="border: 2px">
</p>

> This is a Flag Translation with a simple style template

<p align="left">
<img width="35%" height="35%" src="https://tmajesty.xyz/img/flag_standard.png">
</p>

> This one adopt the default standard style that has more enrichment like link to original message (**Jump to original message!**) and other info about wich user have requested the translation and who is the author of original message.

> [!TIP]
> You can choice what kind of template TMajesty must use in all Flag translations by this command:

| Syntax      | Option |
| :---        |    :----:   |
|```/setup flag-style``` | Simple |```
|```/setup flag-style``` | Default |```

## Auto-Translation at user level (server wide)

This mode activate an auto translation feature for the selected user. So, any time the user that have this function activated write a message, TMajesty translate it to the selected target language.

| Syntax      | Option User | Option Language List 1 | Option Language List 2 | Forced |
| :---        |    :----:   | :----: | :----: | :----: |
|```/setup auto-user``` | ```<user>``` |```<language> or <NEXT>```| ```<language> or <SKIP>```| ```Yes or No``` |

To deactivate this feature at a user, just to type this command:

| Syntax      | Option User | 
| :---        |    :----:   | 
|```/setup auto-off-user``` | ```<user>``` |
