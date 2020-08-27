## Executive summary

**[SignDocs](https://signdocs.herokuapp.com)** allows users to digitally sign documents, send those documents to others for signature, and track who has not yet signed. A user can create a digital representation of their signature by either using a selection of fonts or by using a trackpad or mouse. Users can upload a PDF or Word document and then drag and drop different types of fields onto the document for their signees to fill out (e.g. signature, date, name, address). They can then route the document directly to their signees' email and track completion.

### 1. Hosting on Heroku (8/18/20)
  + [Live site](https://signdocs.herokuapp.com)

### 2. New account creation, signin, and guest/demo signin (2 days 8/18/20)
  + Users can sign up, signin, sign out
  + Users can use a demo signin to try the site
  + Users can't use certain features without signing in

### 3. Document upload, storage, and download (2 days 8/21/20)
  + Signed in users can create documents
  + Users can view a list of documents
  + Signed in users can edit their own existing documents
  + Signed out users/guests can view files if owner allows 
  + Uses AWS S3

### 4. Signature creation (2 days 8/25)
  + Users can create and edit their signature using a track pad/mouse, or use a selection of fonts and plain text of their name
  + Uses http://szimek.github.io/signature_pad/

### 5. Apply signatures to documents (2 days)
  + Users can place their signature on prepared documents
  + Uses [React-PDF](https://github.com/wojtekmaj/react-pdf) and [React DnD](https://react-dnd.github.io/react-dnd/about)

### 6. Drag and drop of other fields to documents (2 days)
  + Document owners can add fillable fields like _text_ and _dates_ to a particular location on a document

### 7. Commenting on certain lines of a document (1 day)
  + Signed in users can comment on documents that they have access to
  + Users can edit/delete their own comments
  + Owners of the document can edit/delete all comments
  + Uses all CRUD operations

### 8. Inbox and emailing of documents to other users (2 days)
  + Users can view documents that have been assigned to them for action (e.g. signature)
  + Uses Ruby Action Mailer

### 9. Production README (1 day)
