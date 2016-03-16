This document outlines the API design for organization projects. The concept is 
based on the projects [user flow]
(https://drive.google.com/file/d/0BzpiEtMtHC3rM0RlaGt2UVFPMDA/view) and
[project wireframes]
(https://drive.google.com/file/d/0BzpiEtMtHC3reU94eGlrNmlialU/view) that the
platform is going to support initially

## API endpoints

### List all projects for an organization.

#### Request
```
GET /organizations/{organisation-slug}/projects/
Accept: application/json
Content-Type: application/json
Authorization: Token 1398dojk9sd8jf9hsd89hd
```

#### Successful response
```
HTTP/1.1 200 OK
Content-Type: application/json
```

```
[
    {
        "id": "0asjij9asjd8jh8ghashgd7",
        "name": "Region 3 Vineyards",
        "organization": "Habitat for Humanity",
        "country": "Uganda"
        "description: "The FAO, in collaboration with the Ministry, Kasese 
        District and the Makerere University, and with finacial support from 
        the UK Department for international development, has documented property
         rights using the OpenTenure tool, in order to issue Customary 
         Certificate of Occupancy",
        "logo": {
            "mime_type": "image/png",
            "url": "some/url/on/s3"
        },
        "archived": false,
        "urls": ["http://exmaple.com"],
        "contacts": [ // following http://microformats.org/wiki/h-card
            {
                "type": ["hcard"],
                "properties": {
                    "name": ["John Doe"],
                    "email": ["mailto:d.john@example.com"]
            }
            }
        ]
    },
    {
        "id": "0asjij9asjd8jh8ghashgd7",
        "name": "Mapping property rights in Colombia",
        "organization": "Habitat for Humanity",
        "country": "Kenya"
        "description: "Project to map property rights in Colombia",
        "logo": {
            "mime_type": "image/png",
            "url": "some/url/on/s3"
        },
        "archived": false,
        "urls": ["http://exmaple.com"],
        "contacts": [ // following http://microformats.org/wiki/h-card
            {
                "type": ["hcard"],
                "properties": {
                    "name": ["John Doe"],
                    "email": ["mailto:d.john@example.com"]
            }
            }
        ]
    },
]
```

### Create a new project for an organization.

#### Request

The request `Content-Type` must be `multipart/formdata` to allow
uploading files together with other form data.

```
POST /organizations/{organisation-slug}/projects/
Content-Type: multipart/formdata
Authorization: Token 1398dojk9sd8jf9hsd89hd
```

```
---separator---
Content-Disposition: form-data; name="name"

Mapping land rights in Philippines
---separator---
Content-Disposition: form-data; name="description"

Recording property rights in the Philippines
---separator---
Content-Disposition: form-data; name="organization"

Habitat for Humanity
---separator---
Content-Disposition: form-data; name="country"

Philippines
---separator---
Content-Disposition: form-data; name="url"

http://www.habitat.org/
---separator---
Content-Disposition: form-data; name="logo"; filename="logo.png"
Content-Type: image/png

---separator---
Content-Disposition: form-data; name="contacts"
[ // following http://microformats.org/wiki/h-card
  {
    "type": ["hcard"],
    "properties": {
      "name": ["John Doe"],
      "email": ["mailto:d.john@example.com"]
    }
  }
]
---separator---
```

#### Successful response

```
HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": "7etrtjkhgfd4567uhjgfe456h",
  "name": "Mapping land rights in Philippines",
  "country": "Philippines"
  "description: "Recording property rights in the Philippines",
  "logo": "some/url/on/s3",
  "archived": false,

  "contacts": [ // following http://microformats.org/wiki/h-card
    {
      "type": ["hcard"],
      "properties": {
        "name": ["Nicole Smith"],
        "email": ["mailto:n.smith@example.com"]
      }
    }
  ],
  "users": []
}
```

### Get a single project

#### Request
```
GET /organizations/{organisation-slug}/projects/{project-slug}
Accept: application/json
Content-Type: application/json
Authorization: Token 1398dojk9sd8jf9hsd89hd
```

#### Successful response
```
HTTP/1.1 200 OK
Content-Type: application/json
```

```
[
    {
        "id": "0asjij9asjd8jh8ghashgd7",
        "name": "Region 3 Vineyards",
        "organization": "Habitat for Humanity",
        "country": "Uganda"
        "description: "The FAO, in collaboration with the Ministry, Kasese 
        District and the Makerere University, and with finacial support from 
        the UK Department for international development, has documented property
         rights using the OpenTenure tool, in order to issue Customary 
         Certificate of Occupancy",
        "logo": {
            "mime_type": "image/png",
            "url": "some/url/on/s3"
        },
        "archived": false,
        "urls": ["http://exmaple.com"],
        "contacts": [ // following http://microformats.org/wiki/h-card
            {
                "type": ["hcard"],
                "properties": {
                    "name": ["John Doe"],
                    "email": ["mailto:d.john@example.com"]
            }
            }
        ]
    }
]
```