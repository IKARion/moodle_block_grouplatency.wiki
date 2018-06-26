### Getting group latency information
_**Example of request**_
```sh
GET http://cosa-app.fh-luebeck.de:50101/ HTTP/1.1
Content-Type: application/json
Authorization: Token XXX
```
| Paramter | Required | Format | Comment |
| ------ | ------ |------ | ------ |
| userid | + | AN..* | Pseudonymized moodle user ID |
| courseid | + | AN..* | Pseudonymized moodle course ID |
| tutorlvl | + | N..10 | Selected tutor level |
```sh
JSON-Example:
{
  "userid": "2qe",
  "courseid": "p0e",
  "tutorlvl": "3"
}
```

_**Example of success response**_
```sh
HTTP/1.1 200 OK
Content-Type: application/json
```
| Paramter | Required | Format | Comment |
| ------ | ------ |------ | ------ |
| data | + | Array | Array of following data(groupid, postid, tutorstageid, tutortextid) |
| groupid | + | AN..* | Pseudonymized group ID |
| postid | + | AN..* | Pseudonymized forum post ID |
| tutorstageid | + | N..10 | ID of the tutor stage e.g. (1=good, 2=normal, 3=bad) |
| tutortextid | + | N..10 | ID of the tutor text |
| | | | |
| tutortext[n] | + | AN..* | Tutor text |
```sh
JSON-Example:
{
  "data": [
    {
      "groupid": "2qe",
      "postid": "p0e",
      "tutorstageid": "1"
      "tutortextid": "1"
    },
    {
      "groupid": "2qe",
      "postid": "lm4",
      "tutorstageid": "2"
      "tutortextid": "2"
    }
  ],
  "tutortext": {
    "1": "low",
    "2": "middle",
    "3": "hard"
  }
}
```