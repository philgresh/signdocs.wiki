```json
{
  "entities": {
    "users": {
      "234": {
        "id": 234,
        "first_name": "Phil",
        "last_name": "Gresham",
        "email": "philgresham[at]gmail[dot]com"
      },
      "254": {
        "id": 254,
        "first_name": "Bob",
        "last_name": "Zurunckle",
        "email": "bob[at]gmail[dot]com"
      }
    },
    "documents": {
      "532": {
        "id": 532,
        "previewUrl": "aws.bucket/smallsize/532",
        "fileUrl": "aws.bucket/fullsize/532",
        "type": "pdf",
        "contentFields": [3, 53, 54],
        "ownerId": 234,
        "editorIds": [254]
      }
    },
    "contentFields": {
      "3": {
        "id": 3,
        "contentableId": "34",
        "contentableType": "sentinel_block",
        "assigneeId": 254,
        "documentId": 532,
        "bbox": {
          "x0": 200,
          "y0": 200,
          "x1": 400,
          "y1": 300
        }
      },
      "53": {
        "id": 53,
        "contentableId": "35",
        "contentableType": "sentinel_block",
        "assigneeId": 254,
        "documentId": 532,
        "bbox": {
          "x0": 200,
          "y0": 180,
          "x1": 400,
          "y1": 190
        }
      },
      "54": {
        "id": 54,
        "contentableId": "36",
        "contentableType": "signature_block",
        "assigneeId": 234,
        "documentId": 532,
        "bbox": {
          "x0": 200,
          "y0": 410,
          "x1": 400,
          "y1": 510
        }
      }
    },
    "sentinel_blocks": {
      "34": {
        "id": 34,
        "user_id": 234,
        "type": "SIGNATURE",
        "placeholder": "Sign here"
      },
      "35": {
        "id": 35,
        "user_id": 234,
        "type": "DATE",
        "placeholder": "Today's date"
      }
    },
    "signatureBlocks": {
      "36": {
        "id": 36,
        "userId": 254,
        "body": "image/png;base64,R0lGODlhEAAQAMQA...AORHHOVSKudfOulr",
        "pubKey": "MIIEowIBAAKCAQEAsor3s+4Tw7XVuhV5yrRd",
        "styling": {
          "font-family": "Permanent Marker"
        }
      }
    },
    "textBlocks": {},
    "documentChanges": {},
  },
  "session": {
    "currentUser": 234
  },
  "ui": {
    "modalOpen": true
  },
  "errors": {
    "userErrors": [],
    "sessionErrors": []
  }
}
```