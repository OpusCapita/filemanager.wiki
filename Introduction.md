File manager provides possibility to:

- browse file (view folder content, navigate to another folder, sort files by name or size)
- download/upload
- delete
- create new folder
- show folder tree (additionally to browser panel)
- copy
- move (rename)
- edit/view files (only limited set of predefined/configurable file extensions are supported: txt, groovy, js, xml)
- zip/unzip (not sure that it is required if we provide possibility to select multiple files and download them as archive and also provide possibility to upload folders)
- search for file/folder by name mask

Browser could work in read only mode, e.g. no modifications are allowed (delete, create, update operations are prohibited). This part is controlled on server side.

Browser should be able to correctly show large directories and provide user possibility to scroll down "infinitely" by loading/rendering new items using some batch.

File Service REST API should most probably be initially chosen basing on the research. So React based client will use it as foundation. Such REST API should fit UI usage requirements (see above).

One special user case: possibility to put several file managers on the same page and provide possibility to cope filed from one manager to another.
