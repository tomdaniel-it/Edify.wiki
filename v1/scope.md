# Scope v1
The scope of v1 will be described in this document. All features listed in this document should be included in v1 before v1 gets launched.  
No extra features will be added to v1 besides for the ones listed in this document. Feature requests may be made and if approved, they will be added to the scope of a certain version, which may be the current version or a future version.

### General Features
**Access TBD through URL**  
To access TBD, the user needs to alter the URL. Example: domain.com => domain.com/tbd

**Authentication**  
When not authenticated, the user who goes to the custom URL needs to authenticate before being able to access TBD. This will be done with a single username and a single password, simply configured in a config file inside the TBD project.  
There will be a default empty admin account. If not configured, the user will be shown an error message saying he/she has to first configure the admin account, when trying to access TBD.

**Authorization**  
Every request of TBD requires authorization.

**Easy installation**  
The main focus is to make TBD easy to install. A single directory of the project should be added to the root directory of the website to install TBD. One next step would be configuring the admin account with a username and password.

**Logout**  
Wherever the user is inside TBD, he/she will have the option to logout and return to the actual website.

**Support: HTML files**  
Only HTML (.html, .htm) file editing will be supported. If TBD is not able to retrieve the file of the current page (for example it being served by a progress, i.e. Node, .NET, or it being a PWA), the page will still be shown but without the option to edit (and a warning message). The same goes for unsupported file extensions, such as php files.

### TBD Features
**Edit texts**  
The user will be able to edit texts, such as `p, textarea, span`, etc. Probably every tag which contains plain text. Texts may contain other tags, such as `a, img, span, strong`, etc. These tags need to be displayed and be editable for the user in a user friendly way.

**Dynamically loaded content**  
TBD will be able to recognise if content got loaded in dynamically. One example is a JavaScript script which inserts html into the page. This content will not be editable and the user will be notified of this.

**Publish**  
Whenever the user makes changes, the user is told that his changes aren't published yet. A publish button appears after making changes. When clicked, all of the changes will be immediately published to the actual website, replacing the original files.

**Discard changes**  
The user will be able to discard his/her changes, instead of publishing them. This will 'reset' the website to the original version (probably by just refreshing the page).

