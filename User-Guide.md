This page will cover the general use of CMSS. Access to features will vary depending on user-role, instances of these differences will be mentioned where they occur.

## Accounts

#### User Roles

Accounts on CMSS can have one of two 'roles':

* Moderators: who can change the content of webpages, access uploaded media, and edit their account details
* Developers: who can do everything that moderators can, in addition to editing the templates used by webpages and editing the details of all user accounts

#### User Details

All user accounts include an email, a first name, a surname, and a role. These details can be altered at any time.

The email address of users is used to log into the site

#### Lost Passwords

In an instance where a user loses their password, it can be recovered while logging in via a reset link sent via email. These links can also be sent manually by developers who can prompt other users to reset their passwords.

## Templates

This section covers content available only to developers.

#### Fields

Templates can be created and edited via the 'templates' page. Once a new template is created, 'fields' can be added to the template of several types. For a list of available field types, please see the next section in _pages_

Each field will require:

* A title: the name of the field displayed to the user
* A key: the identifying word/phrase associated with the field (this is used to access it via the API)
* A type: the type of media the field will accept, for information about each type, please see the following section of page editing.

#### Template Files

Once the fields are set, you can choose how to present the content by creating a PHP file in the 'templates' folder of the root directory. To do this, you will need to create a file of the same name as the template (in all lowercase). 

From within template files, the content added to fields can be retrieved through the `cmss_field` command in the API, more information here:

## Pages

Pages can be created via the 'pages' section of the CMS, which each page having:

* A title
* A url
* A template

#### Page Templates

Pages are assigned a template that is created and setup by developers. The template that a page uses determines which fields you will have access to edit the content of the webpage.

#### Content Types

* Text: a basic text input.
* Textbox: a 'wysiwyg' style rich text editor.
* Image: an image select option, where users pick images from the media library.
* Loop: a field containing a flexible amount of sub-fields that can be added or removed.

## Media

#### Uploads

Media can be viewed and uploaded via the 'media' page. Uploaded media is required to be of one of these filetypes:

* Fill this in

#### Media Usage

Media can be used to populate 'image' fields on webpages when being edited. This is done by opening the media menu via the 'select media' option, where the image can be selected.

#### Media Access (for developers)

All media uploaded to the CMS is stored in the `/public/uploads` folder, alongside a smaller 'thumbnail' version found in `/public/uploads/thumbs`

## Settings

The CMS also includes a 'settings' page, where two general settings about the site can be controlled:

* The title
* The logo

Both of these things are displayed on search engines, as well as in open tabs in the browser.