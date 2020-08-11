```json
{
  "entities": {
    "users": {
      "234": {
        "first_name": "Phil",
        "last_name": "Gresham",
        "email": "philgresham[at]gmail[dot]com"
      },
      "54": {
        "first_name": "Bob",
        "last_name": "Zurunckle",
        "email": "bob[at]gmail[dot]com"
      }
    },
    "documents": {
      "532": {
        "previewUrl": "aws.bucket/smallsize/532",
        "type": "pdf",
        "contentFields": [3, 53, 54],
        "author": 234,
        "assignee": 54
      }
    },
    "contentFields": {
      "3": {
        "type": "SENTINEL-SIGNATURE",
        "assignee": 54,
        "bbox": {
          "x0": 200,
          "y0": 200,
          "x1": 400,
          "y1": 300
        }
      },
      "53": {
        "type": "SENTINEL-DATE",
        "assignee": 54,
        "bbox": {
          "x0": 200,
          "y0": 180,
          "x1": 400,
          "y1": 190
        }
      },
      "54": {
        "type": "SIGNATURE",
        "assignee": 234,
        "bbox": {
          "x0": 200,
          "y0": 410,
          "x1": 400,
          "y1": 510
        }
      }
    },
    "signatures": {
      "54": {
        "body": "image/png;base64,R0lGODlhEAAQAMQA...AORHHOVSKudfOulr",
        "pubKey": "MIIEowIBAAKCAQEAsor3s+4Tw7XVuhV5yrRd"
      }
    }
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