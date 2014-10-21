# Access
The Memrise API was designed for internal use only.  It currently has no limitations on its use like authentication and rate limiting.  Please use the API responsibly to avoid overwhelming Memrise's servers.

# Endpoints
The following URLs provide access to Memrise data:
* [/api/thing/get](https://github.com/carpiediem/memrise-enhancement-suite/wiki/Unofficial-Documentation-for-the-Memrise-API#apithingget)
* [/ajax/metrics/ltm_graph](https://github.com/carpiediem/memrise-enhancement-suite/wiki/Unofficial-Documentation-for-the-Memrise-API#ajaxmetricsltm_graph)
* [/ajax/metrics/fancy_tests_graph](https://github.com/carpiediem/memrise-enhancement-suite/wiki/Unofficial-Documentation-for-the-Memrise-API#ajaxmetricsfancy_tests_graph)
* [/ajax/metrics/learning_streak_graph](https://github.com/carpiediem/memrise-enhancement-suite/wiki/Unofficial-Documentation-for-the-Memrise-API#ajaxmetricslearning_streak_graph)
* [](https://github.com/carpiediem/memrise-enhancement-suite/wiki/Unofficial-Documentation-for-the-Memrise-API#)
* [](https://github.com/carpiediem/memrise-enhancement-suite/wiki/Unofficial-Documentation-for-the-Memrise-API#)

## /api/thing/get
Returns the user-agnostic details of individual word, including values for each database column (e.g. word, definition, pronunciation, and audio), alternative & accepted variations, and a list of other things to be used in multiple choice questions.
### Parameters
thing_id - the integer corresponding with a specific word (or other item) in a Memrise database.
### Example Request
```
GET http://www.memrise.com/api/thing/get/?thing_id=5530602
```
### Example Response
```
{
    "thing": {
        "attributes": {
            "1": {
                "val": "advb; noun"
            },
            "4": {
                "val": ""
            }
        },
        "creator_id": 113308,
        "id": 5530602,
        "columns": {
            "1": {
                "accepted": [],
                "alts": [],
                "typing_corrects": {
                    "2": ["zui4 jin4", "\u6700\u4ee4", "\u524d\u6bb5", "\u524d\u6bb5\u65f6\u95f4", "\u8fd1\u6765", "\u8fd1\u6bb5\u65f6\u95f4"]
                },
                "val": "\u6700\u8fd1",
                "choices": ["\u597d", "\u4eba", "\u82f1\u56fd", "\u53eb", "\u9752\u83dc", "\u706b\u8f66", "\u4e0a\u6d77", "\u529f\u592b", "\u4f60", "\u5fd9"]
            },
            "2": {
                "accepted": [],
                "alts": [{
                    "id": 1,
                    "val": "nearest"
                }, {
                    "id": 2,
                    "val": "_recent"
                }, {
                    "id": 3,
                    "val": "soon"
                }, {
                    "id": 4,
                    "val": "_recently, lately"
                }, {
                    "id": 5,
                    "val": "_closest"
                }, {
                    "id": 6,
                    "val": "these days"
                }, {
                    "id": 7,
                    "val": "latest"
                }, {
                    "id": 8,
                    "val": "shortest (of routes)"
                }, {
                    "id": 9,
                    "val": "recent"
                }],
                "typing_corrects": {},
                "val": "recently",
                "choices": ["there", "to be", "this", "teacher", "student", "also", "to call", "hand", "England", "to be busy"]
            },
            "3": {
                "accepted": [],
                "alts": [],
                "typing_corrects": {
                    "2": ["qian2 duan4", "qian2 duan4 shi2 jian1", "zui4 ling4", "jin4 lai2", "jin4 duan4 shi2 jian1"]
                },
                "val": "zui4 jin4",
                "choices": ["zai4 jian4", "zheng4 zai4", "jian4", "jiao4", "zhou1 mo4", "dou1, du1", "ji1 dan4", "zai4 jia1", "shang4 ban1", "mang2"]
            },
            "4": {
                "accepted": [],
                "alts": [],
                "typing_corrects": {},
                "val": [{
                    "url": "http://static.memrise.com/uploads/audio/13110807190009_15915_2c8b2.mp3",
                    "id": 1
                }, {
                    "url": "http://static.memrise.com/uploads/audio/32000101210104852.mp3",
                    "id": 2
                }],
                "choices": [{
                    "url": "http://static.memrise.com.s3.amazonaws.com/uploads/audio/13110807185008_14012_30186.mp3",
                    "id": 1
                }, {
                    "url": "http://static.memrise.com.s3.amazonaws.com/uploads/audio/13110807183651_14592_20459.mp3",
                    "id": 1
                }, {
                    "url": "http://static.memrise.com.s3.amazonaws.com/uploads/audio/13110807185329_13992_a0757.mp3",
                    "id": 1
                }, {
                    "url": "http://static.memrise.com.s3.amazonaws.com/uploads/audio/13110807185843_14329_aad79.mp3",
                    "id": 1
                }, {
                    "url": "http://static.memrise.com.s3.amazonaws.com/uploads/audio/13110807184518_14105_fe3f3.mp3",
                    "id": 1
                }, {
                    "url": "http://static.memrise.com.s3.amazonaws.com/uploads/audio/13110807184932_15416_104d5.mp3",
                    "id": 1
                }, {
                    "url": "http://static.memrise.com.s3.amazonaws.com/uploads/audio/13110807183336_13375_f3679.mp3",
                    "id": 1
                }, {
                    "url": "http://static.memrise.com.s3.amazonaws.com/uploads/audio/13110807185755_14077_8bf4c.mp3",
                    "id": 1
                }, {
                    "url": "http://static.memrise.com.s3.amazonaws.com/uploads/audio/13110807182901_14188_52829.mp3",
                    "id": 1
                }, {
                    "url": "http://static.memrise.com.s3.amazonaws.com/uploads/audio/13110807184207_14782_57402.mp3",
                    "id": 1
                }]
            }
        },
        "pool_id": 13535
    }
}
```
## /ajax/metrics/ltm_graph
Returns data necessary to draw [the learning performance graph](http://static.memrise.com/uploads/discuss/2359710000141017103138.png).  This is meant to be a Premium feature, but the API is actually accessible to all Memrise users.  It's not clear to me yet exactly what "ltm" and "forgotten" are measuring.
### Parameters
course_id - the integer corresponding with a specific Memrise course (or 0 for the sum of all courses).
### Example Request
```
GET http://www.memrise.com/ajax/metrics/ltm_graph/?course_id=0
```
### Example Response
```
{
    "total_needs_watering": 751,
    "data": [{
        "date": "2014-09-01",
        "ltm": 745,
        "forgotten": 176
    }, {
        "date": "2014-09-04",
        "ltm": 1498,
        "forgotten": 1058
    }, {
        "date": "2014-09-05",
        "ltm": 776,
        "forgotten": 145
    }, {
        "date": "2014-09-06",
        "ltm": 1132,
        "forgotten": 812
    }, {
        "date": "2014-09-07",
        "ltm": 1019,
        "forgotten": 616
    }, {
        "date": "2014-09-08",
        "ltm": 1409,
        "forgotten": 535
    }, {
        "date": "2014-09-09",
        "ltm": 2109,
        "forgotten": 557
    }, {
        "date": "2014-09-10",
        "ltm": 2643,
        "forgotten": 609
    }, {
        "date": "2014-09-11",
        "ltm": 1680,
        "forgotten": 374
    }, {
        "date": "2014-09-12",
        "ltm": 1577,
        "forgotten": 367
    }, {
        "date": "2014-09-13",
        "ltm": 3114,
        "forgotten": 423
    }, {
        "date": "2014-09-14",
        "ltm": 1594,
        "forgotten": 344
    }, {
        "date": "2014-09-15",
        "ltm": 298,
        "forgotten": 187
    }, {
        "date": "2014-09-16",
        "ltm": 1667,
        "forgotten": 480
    }, {
        "date": "2014-09-18",
        "ltm": 1367,
        "forgotten": 495
    }, {
        "date": "2014-09-20",
        "ltm": 2063,
        "forgotten": 61
    }, {
        "date": "2014-10-21",
        "ltm": 3127,
        "forgotten": 751
    }],
    "slug": null
}
```
## /ajax/metrics/fancy_tests_graph
Returns data necessary to draw the "time of day" accuracy graph.  This is meant to be a Premium feature, but the API is actually accessible to all Memrise users.  The full response includes a 96-element array with statistics fit into 5-minute intervals.
### Parameters
none
### Example Request
```
GET http://www.memrise.com/ajax/metrics/fancy_tests_graph/
```
### Example Response
```
{
    "data": [{
        "correct_resp_time": 9.9,
        "incorrect": 10,
        "time": "6:00",
        "partially_correct": 1,
        "x_axis": 6.0,
        "correct": 98,
        "partially_correct_resp_time": 4.5,
        "incorrect_resp_time": 8.4
    }, {
        "correct_resp_time": 7.2,
        "incorrect": 26,
        "time": "14:15",
        "partially_correct": 3,
        "x_axis": 14.25,
        "correct": 223,
        "partially_correct_resp_time": 7.5,
        "incorrect_resp_time": 11.1
    }, 
    ...
    {
        "correct_resp_time": 4.8,
        "incorrect": 24,
        "time": "16:15",
        "partially_correct": 3,
        "x_axis": 16.25,
        "correct": 372,
        "partially_correct_resp_time": 20.5,
        "incorrect_resp_time": 7.9
    }]
}
```
## /ajax/metrics/learning_streak_graph
Returns data necessary to draw [the learning streak calendar](http://static.memrise.com/uploads/discuss/2359710000141017103138.png).  This is meant to be a Premium feature, but the API is actually accessible to all Memrise users.  The full response includes a 365-element array with statistics for each day of the past year.
### Parameters
none
### Example Request
```
GET http://www.memrise.com/ajax/metrics/learning_streak_graph/
```
### Example Response
```
{
    "longest_streak": 15,
    "current_streak": 2,
    "attendance_data": [{
        "day": "2013-10-21",
        "num_events": 0
    }, {
        "day": "2013-10-22",
        "num_events": "401"
    },
    ...
    {
        "day": "2014-10-18",
        "num_events": 0
    }, {
        "day": "2014-10-19",
        "num_events": "15"
    }, {
        "day": "2014-10-20",
        "num_events": "162"
    }],
    "total_days_learned": 232
}
```
## /
Returns ...
### Parameters
none
### Example Request
```
GET http://www.memrise.com/
```
### Example Response
```
```
## /
Returns ...
### Parameters
none
### Example Request
```
GET http://www.memrise.com/
```
### Example Response
```
```