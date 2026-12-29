# Tools: Language

Vehicle Spy has support for multiple languages. To change the language, select [Tools](../) -> [Utilities](./) -> Language. Vehicle Spy must be offline.

![Figure 1: The Language Setup dialog.](../../../.gitbook/assets/Language.gif)

### Select a Language

1. On the **Current Language** tab (Figure 1), select a language.
2. Save your work, and then click **OK**.
3. Click **Restart**. Vehicle Spy restarts with the new language.

### Create a Language

If the language that you want is not in the list, you can create it. Use **English (default)** when you do this. If another language is in use, the new file has the text of that language.

1. On the **Tools** tab, click **Create New Language...**.
2. Enter a name for the language. Vehicle Spy creates a file with this name and the extension .lang.
3. Click **Show Languages Folder...** to open the folder that holds the language files. The default folder is C:\\IntrepidCS\\Vehicle Spy 3\\Language.
4. Close Vehicle Spy, and then edit the file in a text editor, such as Notepad. Save it with UTF-16 LE encoding, or Vehicle Spy cannot read it.

Each line of text has the English text, an equals sign, and the translated text. Change only the text after the equals sign. Do not change blank lines or lines that start with an asterisk (*). The "&" comes before the letter that is used with the Alt key.

For example, these lines are from a Spanish file:

E\&xit=Salida\
\&Open...=Abierta\
\&File=Archivo\
\&New=Nuevo

In English, E\&xit appears as Exit, and Alt+X selects it.

### Update a Language File

New versions of Vehicle Spy can have new text that is not in your language file. To add it, select the language on the **Current Language** tab, and then click **Update Language File...**. This also changes Vehicle Spy to that language. Vehicle Spy adds the missing text in English and puts a line with TODO after each one. Close Vehicle Spy, translate the new text, and delete the TODO lines.
