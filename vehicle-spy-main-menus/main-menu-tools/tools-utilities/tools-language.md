# Tools: Language

Vehicle Spy has support for multiple languages. To change the language, select [Tools](../) -> [Utilities](./) -> Language. Vehicle Spy must be offline.

![Figure 1: The Language Setup dialog.](../../../.gitbook/assets/Language.gif)

### Select a Language

1. On the **Current Language** tab (Figure 1), select a language.
2. Save your work, and then click **OK**.
3. Click **Restart**. Vehicle Spy restarts with the new language.

### Create a Language

If the language that you want is not in the list, you can create it. Use **English (default)** when you do this. If another language is in use, the new file has the text of that language.

1. On the **Tools** tab, click **Create New Language...** (Figure 2:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif)).
2. Enter a name for the language (Figure 2:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smTwo.gif)) and press **Enter**. Vehicle Spy creates a file with this name and the extension .lang. This can take a few seconds. When a message asks you to close Vehicle Spy, click **OK**.
3. Click **Show Languages Folder...** (Figure 2:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smThree.gif)) to open the folder that holds the language files. The default folder is C:\\IntrepidCS\\Vehicle Spy 3\\Language.
4. Close Vehicle Spy, and then edit the file in a text editor, such as Notepad. Save it with UTF-16 LE encoding, or Vehicle Spy cannot read it.

![Figure 2: Create a language file on the Tools tab.](../../../.gitbook/assets/language-create.png)

Each line of text has the English text, an equals sign, and the translated text. Change only the text after the equals sign. Do not change blank lines or lines that start with an asterisk (*). The "&" comes before the letter that is used with the Alt key.

Figure 3 shows four lines of a new file, and the same lines translated to French.

![Figure 3: Change only the text after the equals sign.](../../../.gitbook/assets/language-file.png)

In English, E\&xit appears as Exit, and Alt+X selects it. In French, \&Quitter appears as Quitter, and Alt+Q selects it.

### Update a Language File

New versions of Vehicle Spy can have new text that is not in your language file. To add it:

1. On the **Current Language** tab, select the language (Figure 4:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif)).
2. Click **Update Language File...** (Figure 4:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smTwo.gif)). This also changes Vehicle Spy to that language. A message shows how many lines were added. Click **OK**.
3. When a message asks you to close Vehicle Spy, click **OK**, and then close Vehicle Spy.
4. Open the file in a text editor. Vehicle Spy adds the missing text in English and puts a line with TODO after each one. Translate the new text and delete the TODO lines (Figure 5).

![Figure 4: Update a language file on the Current Language tab.](../../../.gitbook/assets/language-update.png)

![Figure 5: The new text in the file, before and after you translate it.](../../../.gitbook/assets/language-todo.png)
