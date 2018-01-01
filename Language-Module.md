# About this module
This module handles all text localizations used in the gamemode.

**Adding/Overwriting a Language:**
* Any files in addons/whatever/lua/tttlanguages/ will be loaded as a new language.
* The file name will behave as the language ID so keep it simple.
* You can override built in TTT languages by making your new language have the same file name as the existing one you want to overwrite.

When creating your own language file simply format it as so:
>L.phrase = "Translated text"

**Adding phrases to a language:**
* Use TTT.Languages.AddPhrase in the TTT.PostLibraryLoaded hook. Can be used to override existing phrases.
>TTT.Languages.AddPhrase("insult", "english", "You smell, why don't you take a shower nerd.")

## Functions
**TTT.Languages.GetServerDefaultLanguage** - _Shared_
* Returns: String of current server default language.

**TTT.Languages.GetClientLanguage** - _Client_
* Returns: String of client's currently set language.

**TTT.Languages.GetTable** - _Client_
* Returns: Table of all available language phrases and their translations for the client's current language.

**TTT.Languages.GetPhrase** - _Client_
* Desc: Given a phrase, gives back a corresponding string of text according to the client's current language.
* Arg One: String, phrase id.
* Arg Two: Vararg, if the phrase has any %s in it, these will substitute into the string.
* Returns: String, translated and with any substitutions.

**TTT.Languages.AddPhrase** - _Client_
* Desc: Adds a new phrase to a given language, needs to be re-added after map changes.
* Arg One: String, phrase for the translation.
* Arg Two: String, language ID for what language this phrase is for. You can use 'ttt_language_list' to find the language IDs.
* Arg Three: String, translated phrase.

**TTT.Languages.SetServerDefaultLanguage** - _Server_
* Desc: Sets the server default language.
* Arg One: String, language ID.

**TTT.Languages.IsValid** - _Shared_
* Desc: Sees if the given language ID is valid.
* Arg One: String, language ID.
* Returns: Boolean, is the language ID valid on this server.

**TTT.Languages.Initialize** - _Shared_
* Desc: Initializes the language system. You can call this to update any changes to language files.

## Commands
**ttt_language** - _Client_
* Desc: Lets the client's current language. Use 'ttt_language_list' to see available languages.

**ttt_language_list** - _Shared_
* Desc: Prints all available languages on the server.

**ttt_language_default** - _Server_
* Desc: If given no arg, returns the server's default language. If given an arg, sets the server's default language.
* Arg One: (Optional) If supplied with a valid language ID, this will become the new server default language.