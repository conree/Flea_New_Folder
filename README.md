# New Folder in the Item Menu for Flea

A [Flea](https://github.com/thisisgm/flea) plugin that adds **New Folder** to the right-click menu
of files and folders.

Flea itself offers New Folder only in the menu you get by right-clicking blank space, and a full
folder may have none. With this plugin, right-click any file or folder, choose **New Folder**, and
a new folder appears in the folder you are looking at, with its name ready to type.

## Requirements

- Flea 0.4.3 or later (tested on 0.4.3).
- Python 3.

## Install

```sh
flea plugin add https://github.com/conree/Flea_New_Folder.git
flea plugin enable si.new-folder
```

## Notes

- The plugin runs Flea's own New Folder action, the same one as `Ctrl+Shift+N`, in the window the
  menu was opened in. The folder is made in the folder being shown, not inside the item you clicked,
  and the clicked items are not touched.
- As with Flea's own New Folder, the folder exists as soon as you choose the entry. Escape keeps it
  under the name "New Folder"; Flea's undo removes it.
- Flea can't show a plugin's menu item for more than a few hundred selected items, so the entry is
  offered for selections of up to 512.
- Nothing is sent anywhere.

## Licence

MIT. See [LICENSE](LICENSE).
