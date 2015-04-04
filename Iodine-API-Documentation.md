This is an attempt to document various API endpoints that Iodine provides, in the hope that it may be useful to other developers. Note that this documentation is unofficial; that is, not sanctioned by anyone. All paths are relative to https://iodine.tjhsst.edu/, or to the path to an Iodine installation.

Creating this page was quite an adventure; alas, Iodine is soon to be replaced by its successor, [Ion](https://github.com/tjcsl/ion). Here's to hoping that Ion will have more complete and less hacky API coverage.

# Table of Contents
* [[Authentication|Iodine-API-Documentation#authentication]]
  * [[Authentication error|Iodine-API-Documentation#authentication-error]]
  * [[Login (POST /api/)|Iodine-API-Documentation#login-post-api]]
  * [[Logout (GET /logout)|Iodine-API-Documentation#logout-get-logout]]
* [[Day Schedule|Iodine-API-Documentation#day-schedule]]
  * [[Block|Iodine-API-Documentation#block]]
  * [[Schedule|Iodine-API-Documentation#schedule]]
  * [[GET /ajax/dayschedule/json{?date}|Iodine-API-Documentation#get-ajaxdayschedulejsondate]]
  * [[GET /ajax/dayschedule/json_exp{?start,end}|Iodine-API-Documentation#get-ajaxdayschedulejson_expstartend]]
  * GET /api/dayschedule{?date}
* [[Eighth|Iodine-API-Documentation#eighth]]
  * [[Block|Iodine-API-Documentation#block-1]]
  * [[Activity|Iodine-API-Documentation#activity]]
  * [[GET /api/eighth/list_blocks{/uid}{?start_date,daysforward}|Iodine-API-Documentation#get-apieighthlist_blocksuidstart_datedaysforward]]
  * GET /api/eighth/get_block/{bid}{/uid}
  * GET /api/eighth/list_activities/{bid}
  * [[GET /api/eighth/get_activity/{aid}|Iodine-API-Documentation#get-apieighthget_activityaid]]
  * POST /api/eighth/signup_activity
  * GET /api/eighth/history{/uid}
  * GET /api/eighth/mostoften{/uid}
  * GET /api/eighth/absences{/uid}{?start_date}
  * GET /eighth/vcp_schedule/favorite/uid/{aid}/bids/{bid}
* [[News|Iodine-API-Documentation#news]]
  * [[Post|Iodine-API-Documentation#post]]
  * [[GET /api/news/show/{id}|Iodine-API-Documentation#get-apinewsshowid]]
  * [[GET /api/news/list{?start,end}|Iodine-API-Documentation#get-apinewsliststartend]]
  * [[GET /news/like/{id}|Iodine-API-Documentation#get-newslikeid]]
  * [[GET /news/read/{id}|Iodine-API-Documentation#get-newsreadid]]
  * [[GET /news/unread/{id}|Iodine-API-Documentation#get-newsunreadid]]
  * GET /cliodine/news/old
  * GET /cliodine/news/archived
  * [[GET /feeds/rss|Iodine-API-Documentation#get-feedsrss]]
* [[Student Directory|Iodine-API-Documentation#student-directory]]
  * [[Info|Iodine-API-Documentation#info]]
  * [[GET /api/studentdirectory/info{/uid}|Iodine-API-Documentation#get-apistudentdirectoryinfouid]]
  * [[GET /api/studentdirectory/classes{/uid}|Iodine-API-Documentation#get-apistudentdirectoryclassesuid]]
  * [[GET /api/studentdirectory/class/{sid}|Iodine-API-Documentation#get-apistudentdirectoryclasssid]]
  * [[GET /api/studentdirectory/search{?q}|Iodine-API-Documentation#get-apistudentdirectorysearchq]]
  * [[GET /api/studentdirectory/pictures{/uid}|Iodine-API-Documentation#get-apistudentdirectorypicturesuid]]



# Authentication
Authentication is required for most APIs, excluding the Day Schedule API.

To remain logged in, you must handle cookies yourself. You must retain the PHPSESSID cookie, and optionally the IODINE_PASS_VECTOR cookie.

Most of the source code pertaining to authentication can be found in [auth.class.php5](https://github.com/tjcsl/iodine/blob/master/modules/auth/auth.class.php5).


## Authentication error
If you make a request through the standard API that requires authentication, but you aren't logged in, you will receive a `401 Unauthorized`. This could be because you never logged in, or your session expired. You should then attempt to authorize.

#### Example Result

```
401 Unauthorized
```

Body:

```xml
<?xml version="1.0" encoding="ISO-8859-1"?>
<auth>
 <error>
  <message>You are not logged in.</message>
  <login_base_url/>
 </error>
</auth>
```


## Login (POST /api/)
To authenticate, submit a POST request to any URL while logged out. Login successes will always return a status of `302 Found`, redirecting to the originally requested page.

Normally, login failures will return the login page with an error code. However, if the URL begins with `/api/`, the server returns a parseable XML representation of the failure, with a status of `200 OK`. A parameter `id` is returned inside the `auth` and `error` tags, the values of which are summarized below. 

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
```

Body:

```
login_username=awilliam&login_password=password
```

#### Example Result (success)
It isn't really clear why there is HTML returned when login succeeds, but there is. It can be ignored. Instead you may want to make sure the status code of the response is 302 Found. If so, make sure not to follow redirects.

Headers:

```
302 Found
Content-Type: text/html
Location: <same as request URL>
Set-Cookie: IODINE_PASS_VECTOR=<encrypted password>; path=/; domain=iodine.tjhsst.edu
Set-Cookie: PHPSESSID=<new session id>; path=/; secure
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

#### Example Result (failure)
Note that the status code for a failure is `200 OK`.

Headers:

```
200 OK
Content-Type: application/xml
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
This invalidates the session ID cookie on the server.

#### Example Result

```
302 Found
Location: https://iodine.tjhsst.edu/
```



# Day Schedule
The Day Schedule API provides the bell schedule at TJHSST for every day. It's usually accurate, and best with dates in the recent past or future. Iodine pulls this data from the official TJ calendar. It corresponds with the *dayschedule* module in Iodine.

This API does not require authentication.

Most of the source code pertaining to this module can be found inside [dayschedule.mod.php5](https://github.com/tjcsl/iodine/blob/master/modules/dayschedule/dayschedule.mod.php5).


## Block
The *Block* resource (JSON) represents a block, or period, inside a certain schedule. It provides the name and start/end times of that block.

### Properties
- `num` The block's position in the schedule; 1-indexed (ex. `1`)
- `name` A human-readable description of the block; may contain HTML (ex. `AMC Test/<br>Study Hall`)
- `times`
  - `start` When the block starts; 12-hour time (ex. `8:30`)
  - `end` When the block ends; 12-hour time (ex. `10:00`)
  - `times` The start and end times concatenated with a hyphen (ex. `8:30 - 10:00`)


## Schedule
The *Schedule* resource (JSON) represents the bell schedule on a single day, consisting of multiple *Block* resources.

### Properties
- `dayname` Human-readable date (e.g. "Tuesday, February 3")
- `summary` Description of the schedule for that day
- `date`
  - `today` The date of the retrieved schedule (ex. `20150203`)
  - `yesterday` (ex. `20150202`)
  - `tomorrow` (ex. `20150204`)
- `schedule` A collection of *Block* resources


### GET /ajax/dayschedule/json{?date}
Returns the *Schedule* resource for a specific date.

The result is a JSON object representation of the *Schedule* resource.

#### Parameters
- `date` (required) Date for which the schedule should be retrieved

#### Example Result
Note that only the first two blocks are listed here.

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
Returns a collection of *Schedule* resources representing the dates ranging from *start* to *end*. 

The result is a JSON map of each day to its corresponding *Schedule* resource, which is represented as a JSON object.

#### Parameters
- `start` (required) Start date to retrieve schedules from (ex. `20150203`)
- `end` (required) End date to retrieve schedules up to (ex. `20150205`)

#### Example Result
Note that only the first two blocks of each day are listed here.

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



# Eighth
The Eighth API allows users to view and sign up for 8th period activities. It corresponds to the *eighth* module in Iodine.

**All methods in this API require the user to be signed in to an Iodine account.**

Most of the source code pertaining to authentication can be found in [eighth.mod.php5](https://github.com/tjcsl/iodine/blob/master/modules/eighth/eighth.mod.php5), as well as in the rest of the files in [that folder](https://github.com/tjcsl/iodine/tree/master/modules/eighth).


## Block
The *Block* resource (XML) represents an 8th period block. This is a scheduled period during the school day during which users may sign up for 8th period activities to attend.

There are often multiple 8th period blocks in the same day, and they are distinguished by a letter, described in the property `type`. In common parlance, a block with type `B` may be referred to as `B-Block` or `8B`.

Activity signups for each block are closed every day at the end of lunch. At this point, the block is marked as `locked` and only the 8th period office may make further modifications.

### Properties
- `bid` The block's ID
- `date` The date when the block takes place
  - `str` Formatted as an ISO date (e.g. `2015-03-06`)
  - `iso` Formatted as an ISO date/time, with the time set to midnight (e.g. `2015-03-06T00:00:00-05:00`)
  - `disp` Formatted as a displayable string (e.g. `March 6, 2015`)
- `disp` A displayable string identifying the block (e.g. `Friday March 6th, 2015 Block A`)
- `type` A letter identifying which 8th period block of the day this is (e.g. `A`, `B`, ... `F`)
- `locked` Whether the block has been locked and no more changes may be made (`0` or `1`)
- `activity` An *Activity* resource representing the activity that the logged-in user has selected


## Activity
The *Activity* resource (XML) represents an 8th period activity, which users may sign up for. *Activity* resources are generally tied to a certain block. However, activities also have properties that are the same across all instances, such as their name. Activities are usually scheduled weeks in advance for a certain block and day of the week (e.g. every Friday B-Block).

Each *Activity* resource is associated with sponsors and rooms. The sponsors of an activity are the staff members responsible for students during that activity. The rooms are where an activity takes place, and must be reserved in advance. The rooms generally determine what capacity each activity has. These are represented by the attributes `block_sponsors` and `block_rooms`.

### Types of activities
"Restricted" activities are not open to all students. Usually, students are placed into one by the 8th period office at the request of a staff member. In this case, if they select another activity, they may not switch back. Sometimes, certain students are allowed to freely sign up for a restricted activity, but not automatically signed up. In this case, the web interface will not display the activity as restricted. However, **the API does not do this**, which [may be a bug](https://github.com/gengkev/thyroxine/issues/8).

"Sticky" activities are those that the 8th period office has placed you into and mandated that you attend. You may not switch to another activity. These include counselor meetings, school-wide activities, remediation, detention, or other special circumstances. Sticky activities are usually restricted, because otherwise you could accidentally sticky yourself into an activity. (There are a few exceptions, for example `40: Curriculum Fair - no 8th period activities (S)`, which can be verified with `get_activity`. The actual behavior is unclear: can you really sticky yourself into an activity?)

"Both blocks" activities take up two blocks, A and B, continuing through the break between those blocks. You must sign up for the activity both blocks, or neither. These include tests that are longer than 40 minutes, such as the Bio Olympiad, Chem Olympiad, or AMC exams.

"One a day" activities, in contrast, are usually popular. As a result, you may *not* sign up for more than one block of the activity.

"Presign" activities are also popular. Signup is restricted to approximately 24 hours in advance, so that those who sign up early do not have an advantage over others.

"Special" activities are not regularly scheduled, and students may find them interesting. They are listed at the top of the web interface, so that they can be easily noticed.

### Properties
Note that there are some differences between the properties of the *Activity* resources returned in the body of the `get_block` method, and those found elsewhere. These are due to different SQL queries being used when only one activity is queried, versus when multiple activities are queried. **In particular, `member_count` and `capacity` are only retrievable with `get_block`.**

There are also defunct properties that differ in availability. For example, `roomchanged` is also only available with `get_block`. However, that property is no longer used; instead, the comment field is changed (see block 2895, with three examples). Another one of those properties is `block_rooms_comma`, which is simply the room names provided by the `block_rooms` tag joined with commas. In contrast, `rooms` and `sponsors` are *not* retrievable with `get_block`, but they have been superseded by `block_rooms` and `block_sponsors`. 

It's not clear what the `calendar` and `advertisement` properties are used for, if they are still used at all.

#### Intrinsic to the activity
These properties are tied to all instances of the activity; they are the same regardless of the block the activity is scheduled for. They depend on only the activity ID.

- `aid` Activity ID
- `name` Name
- `description` Description
- Boolean values (`0` or `1`)
  - `restricted` Whether signup is restricted to certain users
  - `presign` Whether signup is only allowed the day before the activity
  - `oneaday` Whether this activity may be selected only once a day
  - `bothblocks` Whether users must sign up for this activity during both A and B blocks
  - `sticky` Whether users are stuck to this activity (not permitted to select another activity)
  - `special` Whether this activity is a special activity
  - `calendar`

#### Specific to each scheduled activity
These properties are tied to instances of activities scheduled for a specific block. These properties depend on both an activity ID and a block ID.

- `comment` Comment about what's happening in this activity during this block
- `advertisement`
- `bid` The associated block ID
- `block_sponsors` Staff sponsors of this activity
  - `sponsor`
    - `sid` Sponsor ID
    - `fname` First name
    - `lname` Last name
    - `userid` Iodine UID number
- `block_rooms` Rooms in which this activity will take place
  - `room`
    - `rid` Room ID
    - `name` Name
    - `capacity` Capacity
- `member_count` How many people are signed up for this activity *(not always available)*
- `capacity` Maximum number of people that may sign up for this activity; `-1` if capacity is unlimited *(not always available)*
- Boolean values (`0` or `1`)
  - `cancelled` Whether this activity has been cancelled for this block
  - `attendancetaken` Whether this activity's attendance has been taken for this block


## GET /api/eighth/list_blocks{/uid}{?start_date,daysforward}
Retrieves all *Block* resources corresponding to the provided dates. The selected activities listed correspond to the provided UID.

As noted above, the *Activity* resources returned from this method will NOT include the `member_count` or `capacity` fields.

The result is an XML representation of each *Block*, each of which is inside an `block` tag. All of them are children of the `blocks` tag, which is a child of the root `eighth` tag.

#### Parameters
- `uid` (default: current user) The Iodine UID or UID number of the user to obtain the selected activities of; this will fail if the logged-in user does not have permission to view that user's 8th period schedule
- `start_date` (default: date of next block) The date to begin retrieving *Block* resources from
- `daysforward` (default: `99999`) The number of days after the start date to retrieve *Block* resources

#### Example Result

```xml
<?xml version="1.0" encoding="ISO-8859-1"?>
<!DOCTYPE eighth [
 
<!ELEMENT eighth (body,error,debug)>
<!ELEMENT body (block*)>
<!ELEMENT block (bid,date,type,locked)>
<!ELEMENT bid (#PCDATA)>
<!ELEMENT date (#PCDATA)>
<!ELEMENT type (#PCDATA)>
<!ELEMENT locked (#PCDATA)>
<!ELEMENT error (#PCDATA)>
<!ELEMENT debug (#PCDATA)>
]>
<eighth>
  <blocks>
    <block>
      <bid>2922</bid>
      <date>
        <str>2015-03-06</str>
        <iso>2015-03-06T00:00:00-05:00</iso>
        <disp>March 6, 2015</disp>
      </date>
      <disp>Friday March 6th, 2015 Block A</disp>
      <type>A</type>
      <locked>0</locked>
      <activity>
        <aid>204</aid>
        <name>Computer Team (Senior)</name>
        <sponsors/>
        <rooms>
          <room>1</room>
        </rooms>
        <description>Our objective is to practice and enhance problem-solving skills involving programming. We compete in several contests, including USACO, Topcoder, and ACM on the national/international level.</description>
        <restricted>0</restricted>
        <presign>0</presign>
        <oneaday>0</oneaday>
        <bothblocks>0</bothblocks>
        <sticky>0</sticky>
        <special>0</special>
        <calendar>0</calendar>
        <block>
          <bid>2922</bid>
          <date>2015-03-06</date>
          <block>A</block>
          <locked>0</locked>
        </block>
        <bid>2922</bid>
        <block_sponsors>
          <sponsor>
            <sid>1266</sid>
            <fname>Thomas</fname>
            <lname>Rudwick</lname>
            <userid>95</userid>
          </sponsor>
        </block_sponsors>
        <block_rooms>
          <room>
            <rid>1605</rid>
            <name>200 Sys Lab (50)</name>
            <capacity>50</capacity>
          </room>
        </block_rooms>
        <cancelled>0</cancelled>
        <comment></comment>
        <advertisement></advertisement>
        <attendancetaken>0</attendancetaken>
      </activity>
    </block>
    <block>
      <bid>2923</bid>
      <date>
        <str>2015-03-06</str>
        <iso>2015-03-06T00:00:00-05:00</iso>
        <disp>March 6, 2015</disp>
      </date>
      <disp>Friday March 6th, 2015 Block B</disp>
      <type>B</type>
      <locked>0</locked>
      <activity>
        <!-- Activity details omitted -->
      </activity>
    </block>
    <block>
      <bid>2918</bid>
      <date>
        <str>2015-03-09</str>
        <iso>2015-03-09T00:00:00-04:00</iso>
        <disp>March 9, 2015</disp>
      </date>
      <disp>Monday March 9th, 2015 Block B</disp>
      <type>B</type>
      <locked>0</locked>
      <activity>
        <!-- Activity details omitted -->
      </activity>
    </block>
  </blocks>
  <error></error>
  <debug></debug>
</eighth>
```


## GET /api/eighth/get_activity/{aid}
Retrieves the *Activity* with the given AID.

The result is an XML representation of the *Activity* inside of an `activity` tag. This tag is a child of the root `eighth` tag.

#### Parameters
- `aid` AID of the requested *Activity*

#### Example Result

```xml
<?xml version="1.0" encoding="ISO-8859-1"?>
<!DOCTYPE eighth [
 
<!ELEMENT eighth (body,error,debug)>
<!ELEMENT body (#PCDATA)>
<!ELEMENT error (#PCDATA)>
<!ELEMENT debug (#PCDATA)>
]>
<eighth>
  <activity>
    <aid>204</aid>
    <name>Computer Team (Senior)</name>
    <sponsors/>
    <rooms>
      <room>1</room>
    </rooms>
    <description>Our objective is to practice and enhance problem-solving skills involving programming. We compete in several contests, including USACO, Topcoder, and ACM on the national/international level.</description>
    <restricted>0</restricted>
    <presign>0</presign>
    <oneaday>0</oneaday>
    <bothblocks>0</bothblocks>
    <sticky>0</sticky>
    <special>0</special>
    <calendar>0</calendar>
  </activity>
  <error></error>
  <debug></debug>
</eighth>
```



# News
The News API provides access news items that are posted on Iodine. It corresponds to the *news* module in Iodine.

**All methods in this API require the user to be signed in to an Iodine account,** with the exception of [[/feeds/rss|Iodine-API-Documentation#get-feedsrss]], the publicly available RSS feed.

Most of the source code pertaining to this module can be found in [news.mod.php5](https://github.com/tjcsl/iodine/blob/master/modules/news/news.mod.php5) and [newsitem.class.php5](https://github.com/tjcsl/iodine/blob/master/modules/news/newsitem.class.php5).


## Post
The *Post* resource (XML) represents a single news article.

Note: there are several issues with liking articles; namely, **the `liked` property may not change**. See the like method below for details.

### Properties
- `id` ID of the post
- `title` Post title; may contain HTML
- `text` Post body as raw HTML; within a CDATA block in XML
- `posted` Time at which the post was originally posted (ex. `2015-01-27 15:24:36`)
- `expire` Time at which the post will expire
- `groups` The groups that can view the news article
  - `group`
    - `gid`
    - `name`
- `likedcount` Number of users that have liked this post
- Boolean values (`0` or `1`)
  - `liked` Whether the current user has liked this post
  - `read` Whether the current user has marked the article as read
  - `visible` If false, the post is hidden
  - `public` Whether the post should be posted publicly, for example on Twitter


## GET /api/news/show/{id}
Retrieves the *Post* with the given ID.

The result is an XML representation of the *Post* inside of a `post` tag. This tag is a child of the root `news` tag.

#### Parameters
- `id` (required) ID of the requested *Post* resource (ex. `2757`)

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

Posts that are expired are not listed. Additionally, if the logged-in user is not in any of the posts' groups, the post will not be listed. However, articles marked as read are still returned.

The result is an XML representation of each *Post*, each of which is inside a `post` tag. All of them are children of the root `news` tag.

#### Parameters
The posts' positions are sorted by time, with the most recent post having position 0.
- `start` (default `0`) Start position in feed
- `end` (default `10`) End position in feed

#### Example Result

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

Based on basic testing, it appears that **the `liked` attribute does not change** after liking a post, even though the total `likedcount` changes. This has only begun occurring recently (it's probably a bug in Iodine). In addition, even if it were possible to tell whether an article has been liked, this method is inherently subject to race conditions, so do not rely upon its results.

The result is the Iodine news page, located at [/news](https://iodine.tjhsst.edu/news/). Note that the requested article may not even be in the result, so it should be ignored.

#### Parameters
- `id` (required) The id representing the *Post* to like or unlike


## GET /news/read/{id}
Marks a *Post* as read, setting the `read` attribute of the *Post* to `1` for the logged-in user.

The result is the Iodine news page, located at [/news](https://iodine.tjhsst.edu/news/). Note that the requested article may not even be in the result, so it should be ignored.

#### Parameters
- `id` (required) The id representing the *Post* to mark as read


## GET /news/unread/{id}
Marks a *Post* as unread, setting the `read` attribute of the *Post* to `0` for the logged-in user.

The result is the Iodine news page, located at [/news](https://iodine.tjhsst.edu/news/). Note that the requested article may not even be in the result, so it should be ignored.

#### Parameters
- `id` (required) The id representing the *Post* to mark as unread


## GET /feeds/rss
The [RSS feed](https://iodine.tjhsst.edu/feeds/rss) provides public access to Iodine news posts, which can be useful if authentication is not possible. (Snippets are also posted by the [Intranet Twitter account](https://twitter.com/TJIntranet).) However, there are some differences: it is not updated on every request; only public posts are shown; expired posts are not removed; and not as many details are provided.

There is also an [Atom feed](https://iodine.tjhsst.edu/feeds/atom). However, the post body, which is embedded directly and incorrectly labeled as XHTML, is sometimes invalid (thanks Microsoft Office). Trying to parse the Atom feed  will also parse the post body, and will result in parse exceptions. The RSS feed is preferable, as it escapes HTML characters in the post body, rather than trying to embed it directly. When it is parsed, the raw HTML of the post body is produced.

The result is an RSS feed. The structure of this feed differs from that of the standard News API methods.



# Student Directory
The Student Directory API provides access to information on students and staff at TJ, which is restricted based on each user's privacy settings, and the access privileges of the logged-in user. It also provides information on classes.

**All methods in this API require the user to be signed in to an Iodine account.** Even when signed in, the information available depends on the access privileges of the logged-in user.


## Info
The *Info* resource (XML) represents information about a student or staff member at TJ. Note that many of these fields will often not be provided, due to access restrictions.

### Properties
Many of the properties are from LDAP, which means they are sourced from the school administration and FCPS. They can be updated only by consulting the school administration. This has several consequences; for example, non-binary genders are not supported.

#### Name (LDAP)
Note that the web interface displays full names in the format "William (Bill) Jefferson Clinton", which is none of the options below. Wikipedia displays the same name as "William Jefferson 'Bill' Clinton".

- `sn` Surname/Last name (ex. `Clinton`)
- `givenname` Given name (ex. `William`)
- `middlename` Middle name (ex. `Jefferson`)
- `nickname` Nickname (ex. `Bill`)
- `cn` Common name (ex. `William Clinton`)
- `displayname` Display name (ex. `William Jefferson Clinton`)
- `title` Title (ex. `Mr.`)

#### Identity (LDAP)
Note that `tjhsstStudentId` denotes the user's FCPS ID, also known as the student ID (however it also exists for teachers). It is the username used to sign into the FCPS domain on Windows computers, or to sign into [fcpsschools.net]. For students it is a seven-digit numeric code. Normally, only your own ID is visible, but other users' IDs can be found by searching the fcpsschools.net directory [using the Directory API](https://developers.google.com/admin-sdk/directory/v1/guides/search-users) or by using the "Directory" tab in Google Contacts directly.

- `objectclass` (`tjhsstStudent`, `tjhsstTeacher`, ?)
- `iodineuid` Iodine/TJ username (ex. `awilliam`)
- `iodineuidnumber` Iodine UID number, not FCPS ID (ex. `8889`)
- `tjhsstStudentId` FCPS ID number
- `birthday` Date of birth (ex. `20000101`)
- `graduationyear` Year in which the user will graduate (ex. `2017`)
- `gender` Gender (`M`, `F`)
- `homephone` Home phone number (ex. `7035555555`)

#### Address (LDAP)
- `street` Street address (ex. `1600 Pennsylvania Ave NW`)
- `l` City (ex. `Washington`)
- `st` State (ex. `DC`)
- `postalcode` Postal/zip code (ex. `20500`)

#### Contact info (Iodine)
- `mobile` Cell phone number

For the following properties, it is possible to specify multiple values for each field. Normally, each tag contains text. With multiple values, each tag will contain child nodes, which will have tag names equivalent to the regular tag name without the last character. (This was probably intended to strip off an "s".)

Example:
```xml
<!-- Single email address -->
<mail>example@example.com</mail>

<!-- Multiple email addresses -->
<mail>
  <mai>one@example.com</mai>
  <mai>two@example.com</mai>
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

#### Permissions
Permissions indicate the user's privacy settings. For students, there are two sets of permissions. One of them indicates what their parents have approved to be shown on Iodine (ex. `perm-showaddress`) and the other indicates what they have selected in Iodine's settings (ex. `perm-showaddress-self`). Both must be `TRUE` for the information to be shown. For staff members, only the latter settings exist.

Each of these is either `TRUE` or `FALSE`, if present.

- `perm-showaddress(-self)` Address; affects `street`, `l`, `st`, `postalcode` proerties
- `perm-showbirthday(-self)` Birthday; affects `birthday` property
- `perm-showeighth(-self)` 8th period schedule; affects Eighth API
- `perm-showlocker(-self)` Locker number; affects `locker` proeprty
- `perm-showmap(-self)`
- `perm-showpictures(-self)` Pictures; affects the `/pictures` endpoint
- `perm-showschedule(-self)` Enrolled classes; affects `enrolledclass` property and Student Directory API
- `perm-showtelephone(-self)` Home phone; affects `homephone` property

#### Other
- `locker` Presumably the user's locker number, if one is assigned (default `0`)
- `eighthoffice-comments` Comments the 8th period office has made about this user ;)
- `counselor` Iodine UID of the student's counselor
- `is_admin` Whether the user is a sysadmin (`TRUE` or not present)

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

- `tjhsstSectionId` Section ID of a *Section* resource


## Section
The *Section* resource (XML) identifies a section of a course. The terminology is confusing and inconsistent, so instead of the ambiguous term *Class*, these two terms will be used:

* **Course**: What students sign up to take. Each course comprises a specific set of subject material and curriculum that is shared between sections. Courses are listed in the [TJHSST Course Guide](https://fcps.tjhsst.edu/coursemgmt/courses/300/), along with their course ID numbers.
* **Section**: A specific instance of a course. Each section comprises a group of students who are taught together in the same period. Generally, the location and teacher are also the same. While students sign up for courses, the section that they are assigned is determined by scheduling constraints. Each section is identified by the course ID and a section number.

Each course is generally taught in multiple sections, by multiple teachers accross multiple periods. For example, let's say I'm taking Artificial Intelligence 1. The course ID, as seen on the course guide, is `319966`. There are [six sections](https://iodine.tjhsst.edu/studentdirectory/section/319966) of this course, taught by Mr. Stueben and Dr. Torbert during different periods. I am in Mr. Stueben's 6th period section, which has a section number of `04`. So the *Class* resource that I am associated with has a section ID of `31966-04`.

Note that the data provided by this API is not always accurate, and that the data may be fairly screwed up for certain courses, especially PE.

### Properties
Note that there are some differences between the properties of the *Section* resources returned in the body of the `class` method and those found elsewhere. **In particular, `numstudents` and `students` are only retrievable with `class`.**

#### Intrinsic to the course
- `classid` Course ID, identifies the course that this *Class* resource teaches (ex. `319966`)
- `name` An abbreviated title of the course (ex. `Artificial Intell1`)

#### Specific to each section
- `sectionid` Section ID, comprised of the course ID and the section number (ex. `319966-04`)
- `quarters` Quarters during which this section takes place
  - `quarter` (`1`, `2`, `3`, `4`)
- `room` The room where the section is located (ex. `200`)
- `period` Period during which the section takes place (ex. `6`)
- `teacher` An *Info* resource representing the primary teacher of the section
- `numstudents` Number of items in `students`, not total number of students enrolled *(not always available)*
- `students` The students enrolled in this class who have their schedule visible *(not always available)*
  - `student` An *Info* resource representing each student


## GET /api/studentdirectory/info{/uid}
Returns the *Info* resource corresponding to a specific user.

The result is an XML representation of the *Info* resource inside of an `info` tag. This tag is a child of the root `studentdirectory` tag.

#### Parameters
- `uid` (default: current user) The Iodine UID or UID number of the user to retrieve (ex. `awilliam`, `8889`)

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


## GET /api/studentdirectory/classes{/uid}
Returns all *Section* resources corresponding to a specific user. In other words, this returns their class schedule.

As noted above, the *Section* resources returned from this method will NOT include the `num_students` or `students` fields.

The result is an XML representation of each *Section*, each of which is inside an `class` tag. All of them are children of the `classes` tag, which is a child of the root `studentdirectory` tag.

#### Parameters
- `uid` (default: current user) The Iodine UID or UID number of the user to retrieve (ex. `awilliam`, `8889`)

#### Example Result
Note that only two *Section* resources are shown; the rest have been omitted.

```xml
<?xml version="1.0" encoding="ISO-8859-1"?>
<!DOCTYPE studentdirectory [
 
<!ELEMENT studentdirectory (body,error,debug)>
<!ELEMENT body (#PCDATA)>
<!ELEMENT error (#PCDATA)>
<!ELEMENT debug (#PCDATA)>
]>
<studentdirectory>
  <classes>
    <class>
      <sectionid>319966-04</sectionid>
      <classid>319966</classid>
      <quarters>
        <quarter>1</quarter>
        <quarter>2</quarter>
      </quarters>
      <room>200</room>
      <name>Artificial Intell1</name>
      <period>6</period>
      <teacher>
        <objectclass>tjhsstTeacher</objectclass>
        <cn>Michael Stueben</cn>
        <!-- Teacher details omitted -->
      </teacher>
    </class>
    <class>
      <sectionid>001562-10</sectionid>
      <classid>001562</classid>
      <quarters>
        <quarter>1</quarter>
        <quarter>2</quarter>
        <quarter>3</quarter>
        <quarter>4</quarter>
      </quarters>
      <room>000</room>
      <name>Homeroom Grade 10</name>
      <period>8</period>
      <teacher>
        <objectclass>tjhsstTeacher</objectclass>
        <cn>Joan Burch</cn>
        <!-- Teacher details omitted -->
      </teacher>
    </class>
    <!-- More sections omitted -->

    <error>Warning: Undefined variable: v&#13;
&lt;br /&gt;Error number: 8&#13;
&lt;br /&gt;File: &lt;a href='https://iodine.tjhsst.edu/highlight/368/var/www/iodine/modules/studentdirectory/studentdirectory.mod.php5#368'&gt;/var/www/iodine/modules/studentdirectory/studentdirectory.mod.php5:368&lt;/a&gt;</error>
    <debug></debug>
  </classes>
</studentdirectory>
```


## GET /api/studentdirectory/class/{sid}
Returns the *Section* resource corresponding to a section ID.

The result is an XML representation of the *Section* resource inside of an `class` tag. This tag is a child of the root `studentdirectory` tag.

#### Parameters
- `sid` (required) Section ID of the section to retrieve (ex. `319966-04`)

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
  <class>
    <numstudents>12</numstudents>
    <sectionid>319966-04</sectionid>
    <classid>319966</classid>
    <quarters>
      <quarter>1</quarter>
      <quarter>2</quarter>
    </quarters>
    <room>200</room>
    <name>Artificial Intell1</name>
    <period>6</period>
    <teacher>
      <objectclass>tjhsstTeacher</objectclass>
      <cn>Michael Stueben</cn>
      <!-- Teacher details omitted -->
    </teacher>
    <students>
      <student><!-- Student details omitted --></student>
      <student><!-- Student details omitted --></student>
      <student><!-- Student details omitted --></student>
      <student><!-- Student details omitted --></student>
      <student><!-- Student details omitted --></student>
      <student><!-- Student details omitted --></student>
      <student><!-- Student details omitted --></student>
      <student><!-- Student details omitted --></student>
      <student><!-- Student details omitted --></student>
      <student><!-- Student details omitted --></student>
      <student><!-- Student details omitted --></student>
      <student><!-- Student details omitted --></student>
    </students>
    <error></error>
    <debug></debug>
  </class>
</studentdirectory>
```


## GET /api/studentdirectory/search{?q}
Returns *Info* resources matching a given query. Only fields that are accessible by the current user through the `info` method are searched.

The result is an XML representation of each *Info*, each of which is inside an `result` tag. All of them are children of the `search` tag, which is a child of the root `studentdirectory` tag. The search tag has a parameter `q` whose value is the provided query.

#### Parameters
- `q` (required) Query to search for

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
  <search q="awilliam">
    <result>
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
    </result>
    <result>
      <!-- Student details omitted -->
    </result>
    <error></error>
    <debug></debug>
  </search>
</studentdirectory>
```


## GET /api/studentdirectory/pictures{/uid}
Returns an XML file with URLs to pictures corresponding to a specific user.

The URLs in the XML file are of the form `/pictures/{uri}/{type}`, linking to pictures. The picture is always 172 pixels in width, but its height varies around 210-230 pixels. If the picture is available, it will be in JPEG format. If the picture is not available because of access restrictions or because it does not exist, the picture will be a PNG with the words "Picture Not Available".

The result is an XML file with a `pictures` tag, which is the child of the root `studentdirectory` tag. Inside of that are the `main`, `freshman`, `sophomore`, `junior`, and `senior` tags, each of which contains a URL linking to a picture. The image linked to by the `main` tag is determined by the user's Iodine settings.

#### Parameters
- `uid` (default: current user) The Iodine UID or UID number of the user to retrieve (ex. `awilliam`, `8889`)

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
  <pictures>
    <main>https://iodine.tjhsst.edu/pictures/8889</main>
    <freshman>https://iodine.tjhsst.edu/pictures/8889/freshmanPhoto</freshman>
    <sophomore>https://iodine.tjhsst.edu/pictures/8889/sophomorePhoto</sophomore>
    <junior>https://iodine.tjhsst.edu/pictures/8889/juniorPhoto</junior>
    <senior>https://iodine.tjhsst.edu/pictures/8889/seniorPhoto</senior>
    <error></error>
    <debug></debug>
  </pictures>
</studentdirectory>
```