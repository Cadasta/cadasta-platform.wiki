# Integrating with GeoODK

1. Create the questionnaire that you want to use. Please use this one as a template: <br>
[standard_cadasta_questionnaire_0.2](https://docs.google.com/spreadsheets/d/1QsqMTLlPH5KVbBcgnh6MHWkIR0pIFchVzkqBSoL92fA/edit?usp=sharing)
<br><br>One change lines that are white. Greyed out lines are necessary for model object creation and should remain exactly how they currently are.

2. Upload this questionnaire to your project by going to edit your project details.

3. Go to the GeoODK collect app, go to __general settings__, then __Configure platform settings__. <br><br>
In the URL field, replace the current URL with `https://platform.cadasta.org/collect` (or, if running in development, `http://<your_local_id_address>:8000/collect`.
<br><br>Add your Cadasta platform username and password into the fields below this.

4. Go back to the Collect app homepage, and click __Get Blank Form__. You'll be asked to enter your Cadasta username and password again. You should see a list of questionnaires you've upload to Cadasta. Select the questionnaire you want to use.

5. Fill out the survey, and send the finalized form to Cadasta. The information you collected in the field should be automatically uploaded to your project page on the Cadasta platform.


# GeoODK API
__Note:__ These endpoints do not begin with `/api/<version>/`. i.e. `http://localhost:8000/collect/` NOT `http://localhost:8000/api/v1/collect/`

# Get questionnaire of a project

## Request

```
GET /collect/
Content-Type: text/xml
Authorization: Token 1398dojk9sd8jf9hsd89hd
```

## Successful response

```
HTTP/1.1 200 OK
Content-Type: text/xml

<xforms xmlns="http://openrosa.org/xforms/xformsList">
    <xform>
        <formID>standard_cadasta_questionnaire_0.4</formID>
        <name>standard_cadasta_questionnaire_0.4</name>
        <version>1</version>
        <hash>c37e7a34f390ddafeddb41a65256bfb9</hash>
        <downloadUrl>
        http://<your_local_id_address>/media/s3/uploads/standard_cadasta_questionnaire_0.4.xml
        </downloadUrl>
    </xform>
</xforms>

```

## Errors

Invalid Username or Password

```
<?xml version="1.0" encoding="utf-8"?>
<xforms xmlns="http://openrosa.org/xforms/xformsList">
<detail>Invalid username/password.</detail>
</xforms>

```

User doesn't have access to any questionnaires

```
<?xml version="1.0" encoding="utf-8"?>
<xforms xmlns="http://openrosa.org/xforms/xformsList"></xforms>
```

# Submit a completed survey

## Request

```
PUT /collect/submission
Content-Type: application/json
Authorization: Token 1398dojk9sd8jf9hsd89hd

{
    "xml_submission_file": <InMemoryUploadedFile: standard_cadasta_questionnaire_0.4.xml (text/xml)>
}
```

`standard_cadasta_questionnaire_0.4.xml` is a completed questionnaire by the same name. The file will typically be sent from GeoODK.

## Response

```
HTTP 1/1 201 Created
Allow: POST, HEAD, OPTIONS
Content-Type: application/json
Date: Mon, 11 Jul 2016 15:52:23 UTC
Location: http://192.168.0.3:8000/collect/submission
Vary: Accept
X-OpenRosa-Accept-Content-Length: 10000000
X-OpenRosa-Version: 1.0
```

## Errors 

No file was submitted.

```
HTTP 400 Bad Request
Allow: POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "xml_submission_file": [
        "The submitted data was not a file. Check the encoding type on the form."
    ]
}
```

User is not found

```
HTTP 401 Unauthorized
Allow: POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept
WWW-Authenticate: Basic realm="api"

{
    "detail": "Authentication credentials were not provided."
}
```