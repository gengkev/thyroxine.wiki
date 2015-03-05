This is an attempt to document the unofficial API of Iodine. Note that this documentation is also unofficial, that is, not sanctioned by anyone. All paths are relative to https://iodine.tjhsst.edu/.

# Table of Contents
* [[Authentication|Iodine-API-Documentation#authentication]]
  * [[Login (POST /api/)|Iodine-API-Documentation#login-post-api]]
  * [[Logout (GET /logout)|Iodine-API-Documentation#logout-get-logout]]
* [[Day Schedule|Iodine-API-Documentation#day-schedule]]
  * [[Block|Iodine-API-Documentation#block]]
  * [[Schedule|Iodine-API-Documentation#schedule]]
  * [[GET /ajax/dayschedule/json{?date}|Iodine-API-Documentation#get-ajaxdayschedulejsondate]]
  * [[GET /ajax/dayschedule/json_exp{?start,end}|Iodine-API-Documentation#get-ajaxdayschedulejson_expstartend]]
* Eighth
* [[News|Iodine-API-Documentation#news]]
  * [[Post|Iodine-API-Documentation#post]]
  * [[GET /api/news/show/{id}|Iodine-API-Documentation#get-apinewsshowid]]
  * [[GET /api/news/list{?start,end}|Iodine-API-Documentation#get-apinewsliststartend]]
  * [[GET /news/like/{id}|Iodine-API-Documentation#get-newslikeid]]
  * [[GET /news/read/{id}|Iodine-API-Documentation#get-newsreadid]]
  * [[GET /news/unread/{id}|Iodine-API-Documentation#get-newsunreadid]]
* [[Student Directory|Iodine-API-Documentation#student-directory]]
  * [[Info|Iodine-API-Documentation#info]]
  * [[GET /api/studentdirectory/info/{uid}|Iodine-API-Documentation#get-apistudentdirectoryinfouid]]

# Authentication
Authentication is required for most APIs, excluding the Day Schedule API.

To remain logged in, you must handle cookies yourself. You must retain the PHPSESSID cookie, and optionally the IODINE_PASS_VECTOR cookie.

Most of the source code pertaining to authentication can be found in [auth.class.php5](https://github.com/tjcsl/iodine/blob/master/modules/auth/auth.class.php5).

## Login (POST /api/)
To authenticate, submit a POST request to any URL while logged out. Login successes will always return a status of `302 Found`, redirecting to the originally requested page.

Normally, login failures will return the login page with an error code. However, if the URL begins with `/api/`, the server returns a parseable XML representation of the failure, with a status of `200 OK`. A parameter `id` is returned inside the `auth` and `error` tags, whose values are summarized below. 

- 0: unknown
- 1: bad_password
- 2: not_in_database
- 3: bad_username
- 4: tj_email_suffix
- 5: not_yet_active

The normal user interface displays more detailed explanations when a login failure occurs. To see them, examine the source code of [the login form](https://github.com/tjcsl/iodine/blob/master/templates/login/login.tpl#L65), where the errors are displayed.

#### Parameters
These are sent in the POST body of the request with content type `application/x-www-form-urlencoded`.

- `login_username` (required) The username to log in with (ex. `awilliam`)
- `login_password` (required) The password to log in with (ex. `password`)

#### Example Request
Headers:
```
POST /api/
Content-Type: application/x-www-form-urlencoded
...
```
Body:
```
login_username=awilliam&login_password=password
```

#### Example Result (success)
It isn't really clear why there is HTML returned when login succeeds, but there is. It can be ignored. Instead you may want to make sure the status code of the response is 302 Found.

Headers:
```
302 Found
Content-Type: text/html
Location: <same as request URL>
Set-Cookie: IODINE_PASS_VECTOR=<encrypted password>; path=/; domain=iodine.tjhsst.edu
Set-Cookie: PHPSESSID=<new session id>; path=/; secure
...
```
Body:
```html
<script type="text/javascript" src="https://iodine.tjhsst.edu/www/js/cookie.js"></script>
<script type="text/javascript" src="https://iodine.tjhsst.edu/www/js/genresize.js"></script>
<script type="text/javascript" src="https://iodine.tjhsst.edu/www/js/ieemu.js"></script>
<script type="text/javascript">
	var default_width = '70%';
</script>
<script type="text/javascript" src="https://iodine.tjhsst.edu/www/js/debug.js"></script>undefined</body>undefined</html>
```

##### Example Result (failure)
Headers:
```
200 OK
Content-Type: application/xml
...
```
Body:
```xml
<?xml version="1.0" encoding="ISO-8859-1"?>
<auth>
  <error>
    <success>false</success>
    <loginerror/>
    <id>1</id>
    <message>Login failed.</message>
    <login_base_url>https://iodine.tjhsst.edu/</login_base_url>
  </error>
</auth>
```

## Logout (GET /logout)

#### Example Result
```
302 Found
Location: https://iodine.tjhsst.edu/
```

# Day Schedule
The Day Schedule API provides the bell schedule at TJHSST for every day. It's mostly accurate and works best with dates in the recent past or future. Iodine pulls this data from the official TJ calendar. It corresponds with the *dayschedule* module in Iodine.

This API does not require authentication.

Most of the source code pertaining to this module can be found inside [dayschedule.mod.php5](https://github.com/tjcsl/iodine/blob/master/modules/dayschedule/dayschedule.mod.php5).

## Block
The start and end times of a block, or period, inside a certain schedule.

### Properties
- `num` The position in the schedule (1-indexed). Not always the same as the period number.
- `name` A human-readable description of the period. May contain `<br>`.
- `times`
  - `start` When the block starts
  - `end` When the block ends
  - `times` The start and end times in a human-readable form.
            
## Schedule
The schedule for a single day.

### Properties
- `dayname` Human-readable date, e.g. "Tuesday, February 3"
- `summary` Description of the schedule for that day
- `date`
  - `today` The date of the retrieved schedule (ex. `20150203`)
  - `yesterday` (ex. `20150202`)
  - `tomorrow` (ex. `20150204`)
- `schedule` An array of Block resources.


### GET /ajax/dayschedule/json{?date}
Returns the *Schedule* for a specific date.

#### Parameters
- `date` (required) Date for which the schedule should be retrieved

#### Example Result
A *Schedule* resource. Only the first two blocks are listed here.
```json
{  
    "dayname": "Tuesday, February 3",
    "summary": "Modified Blue Day with AMC",
    "date": {
        "tomorrow": "20150204",
        "yesterday": "20150202",
        "today": "20150203"
    },
    "schedule": {  
        "date": "20150203",
        "period": [
            {
                "num": 1,
                "name": "AMC Test\/<br>Study Hall",
                "times": {  
                    "start": "8:30",
                    "end": "10:00",
                    "times": "8:30 - 10:00"
                }
            },
            {  
                "num": 2,
                "name": "Period 1",
                "times": {  
                    "start": "10:10",
                    "end": "11:20",
                    "times": "10:10 - 11:20"
                }
            }
        ]
    }
}
```

## GET /ajax/dayschedule/json_exp{?start,end}
Returns a collection of *Schedule* objects in dates ranging from *start* to *end*.

#### Parameters
- `start` (required) Start date to retrieve schedules from (ex. `20150203`)
- `end` (required) End date to retrieve schedules up to (ex. `20150205`)

#### Example Result
Map of each day to its corresponding *Schedule*. Only the first two blocks of each day are listed here.
```json
{  
    "20150203": {  
        "dayname": "Tuesday, February 3",
        "summary": "Modified Blue Day with AMC",
        "date": {  
            "tomorrow": "20150204",
            "yesterday": "20150202",
            "today": "20150203"
        },
        "schedule": {  
            "date": "20150203",
            "period": [  
                {  
                    "num": 1,
                    "name": "AMC Test\/<br>Study Hall",
                    "times": {  
                        "start": "8:30",
                        "end": "10:00",
                        "times": "8:30 - 10:00"
                    }
                },
                {  
                    "num": 2,
                    "name": "Period 1",
                    "times": {  
                        "start": "10:10",
                        "end": "11:20",
                        "times": "10:10 - 11:20"
                    }
                }
            ]
        }
    },
    "20150204": {  
        "dayname": "Wednesday, February 4",
        "summary": "Red Day",
        "date": {  
            "tomorrow": "20150205",
            "yesterday": "20150203",
            "today": "20150204"
        },
        "schedule": {  
            "date": "20150204",
            "period": [  
                {  
                    "num": 1,
                    "name": "Period 5",
                    "times": {  
                        "start": "8:30",
                        "end": "10:05",
                        "times": "8:30 - 10:05"
                    }
                },
                {  
                    "num": 2,
                    "name": "Period 6",
                    "times": {  
                        "start": "10:15",
                        "end": "11:45",
                        "times": "10:15 - 11:45"
                    }
                }
            ]
        }
    }
}
```

# News
The News API provides access news items that are posted on Iodine. It corresponds to the *news* module in Iodine.

**All methods in this API require the user to be signed in to an Iodine account.**

If authentication is not available, you may also choose to examine the [RSS feed](https://iodine.tjhsst.edu/feeds/rss), which also list news posts. However, there are some differences: only public posts are shown, expired posts are not removed, and not as many details are provided. There is also an [Atom feed](https://iodine.tjhsst.edu/feeds/atom); however, this is not recommended. The embedded HTML in the post body, incorrectly labeled as XHTML, is sometimes invalid (thanks Microsoft Office), and will throw parsing exceptions. The RSS feed, on the other hand, escapes HTML characters in the post body.

Most of the source code pertaining to this module can be found in [news.mod.php5](https://github.com/tjcsl/iodine/blob/master/modules/news/news.mod.php5) and [newsitem.class.php5](https://github.com/tjcsl/iodine/blob/master/modules/news/newsitem.class.php5).

## Post
The *Post* resource represents a single news article.

### Properties
- `id` The ID of the post
- `title` The post title (occasionally contains HTML)
- `text` The post body in HTML format (within a CDATA block in XML)
- `posted` The time at which the post was originally posted (ex. `2015-01-27 15:24:36`)
- `expire` The time at which the post will expire and no longer be visible
- `visible` Whether the post is visible (`0` or `1`)
- `public` Whether the post should be posted publicly, for example on Twitter (`0` or `1`) 
- `groups` The groups that can view the news article
- `likedcount` How many users have liked this post
- `liked` Whether the current user has liked this post (`0` or `1`)
- `read` Whether the current user has marked the article as read (`0` or `1`)


## GET /api/news/show/{id}
Retrieves a single *Post* with a given ID.

The result is in XML, with a single `post` tag representing the *Post* within a `news` tag.

#### Parameters
- `id` (required) ID of the news article (ex. `2757`)

#### Example Result
```xml
<news>
    <post>
        <read>0</read>
        <posted>2015-01-27 15:24:36</posted>
        <expire>3000-01-01 00:00:00</expire>
        <visible>1</visible>
        <public>1</public>
        <groups>
            <group>
                <gid>1</gid>
                <name>all</name>
            </group>
        </groups>
        <id>2757</id>
        <title>Adding Value - Leadership Lunch</title>
        <text>
            <![CDATA[
                You don't follow a leader unless they add value to your life?  Why? <div><br /></div><div>Join our Leadership Lunch discussion in T24 tomorrow at 11:40am.</div><div><br /></div><div>#leadnow</div>
            ]]>
        </text>
        <liked>0</liked>
        <likecount>1</likecount>
    </post>
    <error/>
    <debug/>
</news>
```

## GET /api/news/list{?start,end}
Returns a list of *Post* resources between two positions in the overall feed.

Only articles that have not yet expired are listed. (It is not clear how to obtain expired articles, except by examining the RSS feed, guessing ID numbers, or parsing [/news/all](https://iodine.tjhsst.edu/news/all).) However, articles marked as read are still returned.

#### Parameters
The articles' positions are sorted by time, with the most recent article having position 0.
- `start` (default `0`) Start position in feed
- `end` (default `10`) End position in feed

#### Example Result
The result in XML, with multiple `post` tags within an overall `news` tag.

```xml
<news>
    <post>
        <read>0</read>
        <posted>2015-01-27 15:28:18</posted>
        <expire>3000-01-01 00:00:00</expire>
        <visible>1</visible>
        <public>1</public>
        <groups>
            <group>
                <gid>1</gid>
                <name>all</name>
            </group>
        </groups>
        <id>2758</id>
        <title>Field Trip Thursday?</title>
        <text>
            <![CDATA[
                <p class="MsoNormal"><span style="font-size:11pt;font-family:Calibri, 'sans-serif';color:#1F497D;">Students taking a field trip on Thursday, January 29, should report to their 4<sup>th</sup> period teacher during 8<sup>th</sup> period on January 28 to take the make-up exam missed on January 27.  Do not report to the regularly scheduled 8<sup>th</sup> period unless you plan to be in attendance all day on January 29 or do not have a 4<sup>th</sup> period exam.</span></p><p></p>
            ]]>
        </text>
        <liked>0</liked>
        <likecount>0</likecount>
    </post>
    <post>
        <read>0</read>
        <posted>2015-01-27 15:24:36</posted>
        <expire>3000-01-01 00:00:00</expire>
        <visible>1</visible>
        <public>1</public>
        <groups>
            <group>
                <gid>1</gid>
                <name>all</name>
            </group>
        </groups>
        <id>2757</id>
        <title>Adding Value - Leadership Lunch</title>
        <text>
            <![CDATA[
                You don't follow a leader unless they add value to your life?  Why? <div><br /></div><div>Join our Leadership Lunch discussion in T24 tomorrow at 11:40am.</div><div><br /></div><div>#leadnow</div>
            ]]>
        </text>
        <liked>0</liked>
        <likecount>1</likecount>
    </post>
    <error/>
    <debug/>
</news>
```

## GET /news/like/{id}
Either "likes" or "unlikes" a *Post*, modifying the `liked` attribute of the *Post* for the logged-in user. The action that occurs is determined by the current state. For example, if `liked` is currently `0`, this will change it to `1`, and vice versa.

This method is used by the web interface, and is not really a part of the API. However, it may be useful to interact with this module. The request method used by the web interface is GET, although this violates best practice.

The effects of this method appear to be fairly inconsistent, based on basic tests with the web interface. In addition, this method is inherently subject to race conditions. **Do not rely upon its results.**

#### Parameters
- `id` (required) The id representing the *Post* to like or unlike

#### Example Result
The response is the Iodine news page, the same as the one located at [/news](https://iodine.tjhsst.edu/news/). Note that the requested article may not even be in the response, so it should probably be ignored.

In addition, as noted above, the response may be inconsistent with the action that was just performed.


## GET /news/read/{id}
Marks a *Post* as read, setting the `read` attribute of the *Post* to `1` for the logged-in user.

This method is used by the web interface, and is not really a part of the API. However, it may be useful to interact with this module. The request method used by the web interface is GET, although this violates best practice.

#### Parameters
- `id` (required) The id representing the *Post* to mark as read

#### Example Result
The response is the Iodine news page, the same as the one located at [/news](https://iodine.tjhsst.edu/news/). Note that the requested article may not even be in the response, so it should probably be ignored.


## GET /news/unread/{id}
Marks a *Post* as unread, setting the `read` attribute of the *Post* to `0` for the logged-in user.

This method is used by the web interface, and is not really a part of the API. However, it may be useful to interact with this module. The request method used by the web interface is GET, although this violates best practice.

#### Parameters
- `id` (required) The id representing the *Post* to mark as unread

#### Example Result
The response is the Iodine news page, the same as the one located at [/news](https://iodine.tjhsst.edu/news/). Note that the requested article may not even be in the response, so it should probably be ignored.


# Student Directory
The Student Directory API provides access to information on students and staff at TJ, which is restricted based on each user's privacy settings, and the access privileges of the logged-in user. It also provides information on classes.

**All methods in this API require the user to be signed in to an Iodine account.** Even when signed in, the information available depends on the access privileges of the logged-in user.

## Info
The Info resource represents information about a student or staff member at TJ. Note that many of these fields will often not be provided, due to access restrictions.

### Properties
#### Name (LDAP)
- `sn` Surname/Last name (e.g. `Obama`)
- `givenname` Given name (e.g. `Barack`)
- `middlename` Middle name (e.g. `Hussein`)
- `cn` Common name (e.g. `Barack Obama`)
- `displayname` Display name (e.g. `Barack Hussein Obama`)
- `title` Title (e.g. `Mr.`)

#### Identity (LDAP)
- `objectclass` (e.g. `tjhsstStudent`, `tjhsstTeacher`, ?)
- `iodineuid` The Iodine username of the user (e.g. `awilliam`)
- `iodineuidnumber` The Iodine id number of the user, not FCPS ID (e.g. `8889`)
- `tjhsstStudentId` The FCPS ID of the user: only your own is visible
- `birthday` The user's birthday (e.g. `19990101`)
- `graduationyear` The year in which the user will graduate (e.g. `2017`)
- `gender` The user's gender (e.g. `M`, `F`, ?)
- `homephone` Home phone number (e.g. `7035555555`)

#### Address (LDAP)
- `street` Street address (e.g. `1600 Pennsylvania Ave NW`)
- `l` City (e.g. `Washington`)
- `st` State (e.g. `DC`)
- `postalcode` Postal code/zip code (e.g. `20500`)

#### Contact info (Iodine)
- `mobile` Cell phone number

For the following properties, it is possible to specify multiple values for each field. Normally, each tag contains text. With multiple values, each tag will contain child nodes, which will have tag names equivalent to the regular tag name without the last character. (This was probably intended to strip off an "s".)

Example:
```xml
<!-- Single email address -->
<mail>example@example.com</mail>

<!-- Multiple email addresses -->
<mail>
  <mai>example1@example.com</mai>
  <mai>example2@example.com</mai>
</mail>
```

- `telephonenumber` Other phone number
- `mail` Email address
- `webpage` Webpage
- Usernames for messaging services:
  - `aim`
  - `yahoo`
  - `msn`
  - `icq`
  - `googletalk`
  - `jabber`
  - `xfire`
  - `skype`

#### Permissions (Iodine)
These indicate the user's Iodine privacy settings; that is, what they have chosen to show in the Iodine settings.

- `perm-showaddress-self`
- `perm-showtelephone-self`
- `perm-showbirthday-self`
- `perm-showschedule-self`
- `perm-showeighth-self`
- `perm-showmap-self`
- `perm-showpictures-self`
- `perm-showlocker-self`

#### Other
- `locker` Presumably the user's locker number, if one is assigned (default `0`)
- `eighthoffice-comments` Comments the 8th period office has made about this user ;)
- `counselor` The Iodine UID of the student's counselor

#### Classes
All classes are inside the `enrolledclass` tag, which contains more `enrolledclass` tags, which contain comma-separated name/value pairs (presumably some sort of an LDAP reference). The only important one is `tjhsstSectionId`.

Example:
```xml
<enrolledclass>
  <enrolledclass>tjhsstSectionId=740500-01,ou=schedule,dc=tjhsst,dc=edu</enrolledclass>
  <enrolledclass>tjhsstSectionId=001562-10,ou=schedule,dc=tjhsst,dc=edu</enrolledclass>
  <!-- and so on -->
</enrolledclass>
```

- `tjhsstSectionId` ID of the class section; comprised of the course ID and the section number (e.g. `740500-01`)

## GET /api/studentdirectory/info/{uid}
Returns the *Info* resource corresponding to a specific user.

The result is in XML, with a single `info` tag representing the *Info* within a `studentdirectory` tag.

#### Parameters
- `uid` (default: current user) The Iodine UID or UID number of the user to retrieve (e.g. `awilliam`, `8889`)

#### Example Result
```xml
<?xml version="1.0" encoding="ISO-8859-1"?>
<!DOCTYPE studentdirectory [
 
<!ELEMENT studentdirectory (body,error,debug)>
<!ELEMENT body (#PCDATA)>
<!ELEMENT error (#PCDATA)>
<!ELEMENT debug (#PCDATA)>
]>
<studentdirectory>
  <info>
    <objectclass>tjhsstStudent</objectclass>
    <iodineuid>awilliam</iodineuid>
    <iodineuidnumber>8889</iodineuidnumber>
    <cn>Angela William</cn>
    <sn>William</sn>
    <header>TRUE</header>
    <givenname>Angela</givenname>
    <graduationyear>2017</graduationyear>
    <mail>ahamilto@tjhsst.edu</mail>
    <style>i3-light</style>
    <boxcolor>0063ff</boxcolor>
    <mailentries>-1</mailentries>
    <perm-showaddress-self>FALSE</perm-showaddress-self>
    <perm-showtelephone-self>FALSE</perm-showtelephone-self>
    <perm-showbirthday-self>FALSE</perm-showbirthday-self>
    <perm-showschedule-self>FALSE</perm-showschedule-self>
    <perm-showeighth-self>FALSE</perm-showeighth-self>
    <perm-showmap-self>FALSE</perm-showmap-self>
    <perm-showpictures-self>FALSE</perm-showpictures-self>
    <perm-showlocker-self>FALSE</perm-showlocker-self>
    <startpage>news</startpage>
    <chrome>TRUE</chrome>
    <eighthagreement>TRUE</eighthagreement>
    <allset>1</allset>
  </info>
  <error></error>
  <debug></debug>
</studentdirectory>
```