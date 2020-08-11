## Executive summary

SignDocs allows users to digitally sign documents, create documents to send to others for signature, and track who has not yet signed. When signing a document sent by someone else, a user can create a digital representation of their signature using a selection of fonts, or try signing their own using a trackpad or mouse. When creating a document, users can upload a PDF or Word document and then drag and drop different types of fields onto the document for their signees to use (e.g. signature, date, name, address). They can then route the document directly to their signees' emails, who can use the platform to add their information.

### 1. Hosting on Heroku
  + Live site

### 2. New account creation, login, and guest/demo login
  + Users can sign up, sign in, log out
  + Users can use a demo login to try the site
  + Users can't use certain features without logging in

### 3. Document upload, storage, and download
  + Logged in users can create documents
  + Users can view a list of documents that they have created
  + Logged in users can edit existing documents
  + Logged out users/guests can view documents if owner allows 
  + Uses AWS S3

### 4. Signature creation and application to documents
  + Logged in users can comment on documents
  + The comment count is displayed at the head of each document
  + Uses http://pdfkit.org/
  + Uses http://szimek.github.io/signature_pad/

### 5. Drag and drop of other fields to documents
  + Logged in users can add generic fields like _text_ and _dates_ to a particular location on a document
  + Uses https://react-dnd.github.io/react-dnd/docs/backends/html5

### 6. Inbox and emailing of documents to other users
  + Users can view documents that have been 
  + Uses Ruby Action Mailer

### 7. Commenting on certain lines of a document
  + Logged in users can comment on documents that they have access to
  + Users can edit/delete their own comments
  + Owners of the document can edit/delete all comments

### 8. Production README
