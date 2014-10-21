# Access
The Memrise API was designed for internal use only.  It currently has no limitations on its use like authentication and rate limiting.  However, many of the endpoints are only accessible if you are logged into a Memrise account on the same browser.  Please use the API responsibly to avoid overwhelming Memrise's servers.

# Endpoints
Publicly-Available Data:
* /api/pool/get
* /api/course/get
* [/api/thing/get](https://github.com/carpiediem/memrise-enhancement-suite/wiki/Unofficial-Documentation-for-the-Memrise-API#apithingget)
* /api/user/get
* /api/mem/get

User-Specific Statistics:
* /api/thing/stats
* 
* [/ajax/metrics/learning_streak_graph](https://github.com/carpiediem/memrise-enhancement-suite/wiki/Unofficial-Documentation-for-the-Memrise-API#ajaxmetricslearning_streak_graph)
* [/ajax/metrics/ltm_graph](https://github.com/carpiediem/memrise-enhancement-suite/wiki/Unofficial-Documentation-for-the-Memrise-API#ajaxmetricsltm_graph)
* [/ajax/metrics/fancy_tests_graph](https://github.com/carpiediem/memrise-enhancement-suite/wiki/Unofficial-Documentation-for-the-Memrise-API#ajaxmetricsfancy_tests_graph)

Session-Related Data:
* 

Making Changes to Memrise:
* 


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
## /api/garden/register
Submits the result of an answered question & returns details to be stored in the session dictionary.
### Parameters
none
### Example Request
```
POST http://www.memrise.com/api/garden/register/
thing_id:5530669
column_a:2
column_b:1
box_template:multiple_choice
score:1
points:93
update_scheduling:true
time_spent:8025
time_paused:0
num_things_seen:1
course_id:12350
```
### Example Response
```
{
    "points": 93,
    "thinguser": {
        "ignored": false,
        "next_date": "2015-04-19T13:48:25",
        "thing_id": 5530669,
        "growth_level": 18,
        "current_streak": 5,
        "total_correct": 18,
        "column_b": 1,
        "column_a": 2,
        "total_incorrect": 1,
        "mem_id": 84882,
        "user_id": 31715,
        "interval": 180,
        "last_date": "2014-10-21T13:48:25",
        "created_date": "2012-03-18T18:18:00"
    }
}
```
## /api/user/get
Returns ...
### Parameters
user_id - an integer
with_leaderboard - boolean
### Example Request
```
GET http://www.memrise.com/api/user/get/?user_id=32&with_leaderboard=true
```
### Example Response
```
{
    "user": {
        "username": "BenWhately",
        "photo_small": "http://d2rhekw5qr4gcj.cloudfront.net/img/100sqf/from/uploads/profiles/benwhately_121214_1713_55.png",
        "current_follows": false,
        "is_authenticated": true,
        "photo": "http://static.memrise.com/uploads/profiles/benwhately_121214_1713_55.png",
        "rank": "memonist",
        "num_followers": 5051,
        "num_things_flowered": 6279,
        "is_staff": true,
        "follows_current": false,
        "id": 32,
        "url": "/user/BenWhately/",
        "photo_large": "http://d2rhekw5qr4gcj.cloudfront.net/img/400sqf/from/uploads/profiles/benwhately_121214_1713_55.png",
        "email": "ben@memrise.com",
        "leaderboard_name": "BenWhately",
        "num_following": 23,
        "leaderboard": {
            "points_alltime": 3151852,
            "points_day": 106722,
            "points_month": 3845,
            "points_week": 600
        }
    }
}
```
## /
Returns ...
### Parameters
thing_id - 
column_a - 
column_b - 
### Example Request
```
GET http://www.memrise.com/api/mem/get_many_for_thing/?thing_id=5530669&column_a=2&column_b=1
```
### Example Response
```
{
    "mems": [{
        "thumbs_upped": false,
        "rating": 14,
        "search_source": "",
        "text_x_position": 0,
        "image_original": "",
        "text_size": 28,
        "id": 84882,
        "search_engine": "",
        "can_edit": false,
        "text_y_position": 0,
        "author": {
            "username": "BenWhately",
            "photo_small": "http://d2rhekw5qr4gcj.cloudfront.net/img/100sqf/from/uploads/profiles/benwhately_121214_1713_55.png",
            "is_authenticated": true,
            "photo": "http://static.memrise.com/uploads/profiles/benwhately_121214_1713_55.png",
            "num_followers": 5051,
            "num_things_flowered": 6279,
            "is_staff": true,
            "id": 32,
            "url": "/user/BenWhately/",
            "photo_large": "http://d2rhekw5qr4gcj.cloudfront.net/img/400sqf/from/uploads/profiles/benwhately_121214_1713_55.png",
            "email": "ben@memrise.com",
            "leaderboard_name": "BenWhately",
            "num_following": 23
        },
        "absolute_url": "/mem/84882/week-sun-for-the-last-day-of-the-week-rather-than/",
        "image_output_url": "",
        "text": "\"week - sun\" For the last day of the week, rather than being number seven, it is sometimes called \"Week Sun\". Quite like we call it SUN-day. SUNDAY. Week Sun. SUNDAY.",
        "cre": "2010-11-12T05:35:55",
        "flagged": false
    },
    ...
    {
        "thumbs_upped": false,
        "rating": 1,
        "search_source": "",
        "text_x_position": 1,
        "image_original": "",
        "text_size": 28,
        "id": 839073,
        "search_engine": "Bing",
        "can_edit": false,
        "text_y_position": 0,
        "author": {
            "username": "Iamlearningmandarin",
            "photo_small": "http://d2rhekw5qr4gcj.cloudfront.net/img/100sqf/from/uploads/profiles/Iamlearningmandarin_130504_1039_14.jpg",
            "is_authenticated": true,
            "photo": "http://static.memrise.com/uploads/profiles/Iamlearningmandarin_130504_1039_14.jpg",
            "num_followers": 10,
            "num_things_flowered": 189,
            "is_staff": false,
            "id": 1987154,
            "url": "/user/Iamlearningmandarin/",
            "photo_large": "http://d2rhekw5qr4gcj.cloudfront.net/img/400sqf/from/uploads/profiles/Iamlearningmandarin_130504_1039_14.jpg",
            "email": "vick_gopinath@yahoo.com",
            "leaderboard_name": "Iamlearningmandarin",
            "num_following": 21
        },
        "absolute_url": "/mem/839073/qing-qi-ri/",
        "image_output_url": "",
        "text": "qing qi ri",
        "cre": "2013-03-14T13:21:44",
        "flagged": false
    }]
}
```
## /api/mem/choose
Returns ...
### Parameters
none
### Example Request
```
POST http://www.memrise.com/api/mem/choose/
thing_id:5530669
column_a:2
column_b:1
mem_id:84882
```
### Example Response
```
{
    "mem": {
        "rating": 14,
        "search_source": "",
        "text_x_position": 0,
        "thing_id": 5530669,
        "image_original": "",
        "column_b": 0,
        "column_a": 0,
        "text_size": 28,
        "id": 84882,
        "pool": {...},
        "search_engine": "",
        "can_edit": false,
        "text_y_position": 0,
        "author": {...},
        "absolute_url": "/mem/84882/week-sun-for-the-last-day-of-the-week-rather-than/",
        "image_output_url": "",
        "thing": {...},
        "text": "\"week - sun\" For the last day of the week, rather than being number seven, it is sometimes called \"Week Sun\". Quite like we call it SUN-day. SUNDAY. Week Sun. SUNDAY.",
        "cre": "2010-11-12T05:35:55"
    },
    "thinguser": {
        "ignored": false,
        "next_date": "2015-04-19T13:48:25",
        "thing_id": 5530669,
        "growth_level": 18,
        "current_streak": 5,
        "total_correct": 18,
        "column_b": 1,
        "column_a": 2,
        "total_incorrect": 1,
        "mem_id": 84882,
        "user_id": 31715,
        "interval": 180.0,
        "last_date": "2014-10-21T13:48:25",
        "created_date": "2012-03-18T18:18:00"
    },
    "success": true
}
```
## /api/thing/stats
Returns ...
### Parameters
thing_ids - 
### Example Request
```
GET http://www.memrise.com/api/thing/stats/?thing_ids=[5530906,18257605,5530786,17387198,5530964,5530775,5530868,5530693,5530669,34942014]
```
### Example Response
```
{
    "things": [{
        "col_a_type": "text",
        "col_b": "orange juice",
        "col_b_type": "text",
        "col_a": "\u6a59\u6c41",
        "thing_id": 5530786,
        "growth_level": 19,
        "days_to_water": 1
    }, {
        "col_a_type": "text",
        "col_b": "a time",
        "col_b_type": "text",
        "col_a": "\u904d",
        "thing_id": 5530693,
        "growth_level": 14,
        "days_to_water": 119
    }, 
    ...
    {
        "col_a_type": "text",
        "col_b": "wedding ceremony",
        "col_b_type": "text",
        "col_a": "\u5a5a\u793c",
        "thing_id": 18257605,
        "growth_level": 26,
        "days_to_water": 1
    }]
}
```
## /ajax/session_end
Returns ...
### Parameters
none
### Example Request
```
POST http://www.memrise.com/ajax/session_end/
session_params:{"course_id":"12350","session_slug":"water_course"}
total_points:781
accuracy_bonus:108
```
### Example Response
```
{
    "next_action": {
        "url": "/course/12350/executive-mandarin/garden/water/",
        "text": "Continue watering (354)",
        "activity": "water"
    },
    "recorded": true
}
```
## /api/mem/get
Returns ...
### Parameters
mem_id - 
### Example Request
```
GET http://www.memrise.com/api/mem/get/?mem_id=84882
```
### Example Response
```
{
    "mem": {
        "rating": 14,
        "search_source": "",
        "text_x_position": 0,
        "thing_id": 2883206,
        "image_original": "",
        "column_b": 0,
        "column_a": 0,
        "text_size": 28,
        "id": 84882,
        "pool": {
            "can_curate": false,
            "name": "Mandarin",
            "can_moderate": false,
            "attributes": {
                "1": {
                    "kind": "text",
                    "show_at_tests": true,
                    "label": "Part of Speech"
                },
                "2": {
                    "kind": "text",
                    "show_at_tests": false,
                    "label": "Gender"
                }
            },
            "id": 856,
            "columns": {
                "1": {
                    "kind": "text",
                    "typing_disabled": false,
                    "typing_strict": false,
                    "label": "Word",
                    "always_show": false,
                    "classes": [],
                    "keyboard": "",
                    "tapping_disabled": false
                },
                "2": {
                    "kind": "text",
                    "typing_disabled": false,
                    "typing_strict": false,
                    "label": "Definition",
                    "always_show": false,
                    "classes": [],
                    "keyboard": "",
                    "tapping_disabled": false
                },
                "3": {
                    "kind": "text",
                    "typing_disabled": false,
                    "typing_strict": false,
                    "label": "Pronunciation",
                    "always_show": false,
                    "classes": [],
                    "keyboard": "",
                    "tapping_disabled": false
                },
                "4": {
                    "kind": "audio",
                    "typing_disabled": false,
                    "typing_strict": false,
                    "label": "Audio",
                    "always_show": false,
                    "classes": [],
                    "keyboard": "",
                    "tapping_disabled": false
                }
            }
        },
        "search_engine": "",
        "can_edit": false,
        "text_y_position": 0,
        "author": {
            "username": "BenWhately",
            "photo_small": "http://d2rhekw5qr4gcj.cloudfront.net/img/100sqf/from/uploads/profiles/benwhately_121214_1713_55.png",
            "is_authenticated": true,
            "photo": "http://static.memrise.com/uploads/profiles/benwhately_121214_1713_55.png",
            "num_followers": 5051,
            "num_things_flowered": 6279,
            "is_staff": true,
            "id": 32,
            "url": "/user/BenWhately/",
            "photo_large": "http://d2rhekw5qr4gcj.cloudfront.net/img/400sqf/from/uploads/profiles/benwhately_121214_1713_55.png",
            "email": "ben@memrise.com",
            "leaderboard_name": "BenWhately",
            "num_following": 23
        },
        "absolute_url": "/mem/84882/week-sun-for-the-last-day-of-the-week-rather-than/",
        "image_output_url": "",
        "thing": {
            "attributes": {
                "1": {
                    "val": "noun"
                },
                "2": {
                    "val": ""
                }
            },
            "creator_id": 32,
            "id": 2883206,
            "columns": {
                "1": {
                    "accepted": ["Xing Qi Ri "],
                    "alts": [{
                        "id": 1,
                        "val": "_\u661f\u671f\u65e5"
                    }],
                    "typing_corrects": {
                        "2": ["Xing Qi Qi ", "\u661f\u671f\u4e03", "\u661f\u671f\u5929", "Xing Qi Tian  (Xing Qi Ri )", "\u793c\u62dc\u5929", "Zhou Ri ", "Li Bai Ri ", "Xing Qi Ri (Xing Qi Tian )", "\u661f\u671f\u65e5(\u661f\u671f\u5929)", "\u661f\u671f\u5929 (\u661f\u671f\u65e5)", "Xing Qi Tian ", "Li Bai Tian ", "\u793c\u62dc\u65e5", "\u5468\u65e5"]
                    },
                    "val": "\u661f\u671f\u65e5",
                    "choices": ["\u4f7f\u81ea\u52a8\u5316", "\u65b0\u4fee", "\u8d39\u5362\u6770\u57ce", "\u504f\u5dee\u8ba1", "\u53ef\u5438\u6536", "\u5954\u6cfb", "\u516b\u9762\u73b2\u73d1", "\u66ff\u5df4\u56e0", "\u77f3\u849c\u5c5e", "\u8349\u84bf\u8111"]
                },
                "2": {
                    "accepted": [],
                    "alts": [{
                        "id": 1,
                        "val": "_Sunday"
                    }],
                    "typing_corrects": {
                        "1": ["x\u012bngq\u012br\u00ec", "xingqiri"]
                    },
                    "val": "Sunday",
                    "choices": ["biomass", "atrocity", "precell", "Pepsi", "cassimere", "bleachery", "aqualung", "Bermuda", "malloy", "terrorism"]
                },
                "3": {
                    "accepted": [],
                    "alts": [],
                    "typing_corrects": {
                        "1": ["Sunday"],
                        "2": ["li3 bai4 ri4", "xing1 qi1 tian1", "zhou1 ri4", "xing1qi1tian1 (xing1qi1ri4)", "li3 bai4 tian1"]
                    },
                    "val": "xing1 qi1 ri4",
                    "choices": ["xiao1 yan2 tong4", "nian2 kuai4", "gan1 shi1 ji4", "ying4 xiang4 pi2", "nei4 qiang1 shi4", "ke3 chu3 cun2", "qian1 xi1", "hua2 ji1 zhe3", "fa1 xing2 fen1 shu3", "yu4 zhi4 zhi2"]
                },
                "4": {
                    "accepted": [],
                    "alts": [],
                    "typing_corrects": {},
                    "val": [{
                        "url": "http://static.memrise.com/uploads/audio/13110807185538_24771_f6813.mp3",
                        "id": 1
                    }, {
                        "url": "http://static.memrise.com/uploads/audio/32000101211113935.mp3",
                        "id": 2
                    }],
                    "choices": [{
                        "url": "http://static.memrise.com.s3.amazonaws.com/uploads/audio/13110807183909_26841_e0390.mp3",
                        "id": 1
                    }, {
                        "url": "http://static.memrise.com.s3.amazonaws.com/uploads/audio/13110807182718_16643_8adf6.mp3",
                        "id": 1
                    }]
                }
            },
            "pool_id": 856
        },
        "text": "\"week - sun\" For the last day of the week, rather than being number seven, it is sometimes called \"Week Sun\". Quite like we call it SUN-day. SUNDAY. Week Sun. SUNDAY.",
        "cre": "2010-11-12T05:35:55"
    }
}
```
## /api/user/get
Returns ...
### Parameters
none
### Example Request
```
GET http://www.memrise.com/api/user/get/?user_id=32
```
### Example Response
```
{
    "user": {
        "username": "BenWhately",
        "photo_small": "http://d2rhekw5qr4gcj.cloudfront.net/img/100sqf/from/uploads/profiles/benwhately_121214_1713_55.png",
        "current_follows": false,
        "is_authenticated": true,
        "photo": "http://static.memrise.com/uploads/profiles/benwhately_121214_1713_55.png",
        "num_followers": 5051,
        "num_things_flowered": 6279,
        "is_staff": true,
        "follows_current": false,
        "id": 32,
        "url": "/user/BenWhately/",
        "photo_large": "http://d2rhekw5qr4gcj.cloudfront.net/img/400sqf/from/uploads/profiles/benwhately_121214_1713_55.png",
        "email": "ben@memrise.com",
        "leaderboard_name": "BenWhately",
        "num_following": 23
    }
}
```
## /ajax/session
Returns ...
### Parameters
none
### Example Request
```
GET http://www.memrise.com/ajax/session/?course_id=12350&session_slug=water_course
```
### Example Response
```
{
    "boxes": [{
        "water_me": "true",
        "column_a": 2,
        "thing_id": 5530669,
        "column_b": 1,
        "template": "sentinel"
    },
    ...
    {
        "water_me": "true",
        "column_a": 3,
        "thing_id": 5530786,
        "column_b": 1,
        "template": "sentinel"
    }],
    "session": {
        "course_id": 12350,
        "course": {...},
        "slug": "water_course",
        "updates_scheduling": true
    },
    "thinguser_course_ids": {},
    "mems": {
        "5530786": {
            "1510084": {...}
        },
        ...
    },
    "success": true,
    "thingusers": [{
        "ignored": false,
        "next_date": "2014-09-08T04:23:36",
        "thing_id": 5530669,
        "growth_level": 17,
        "current_streak": 4,
        "total_correct": 17,
        "column_b": 1,
        "column_a": 2,
        "total_incorrect": 1,
        "mem_id": 84882,
        "user_id": 31715,
        "interval": 180.0,
        "last_date": "2014-03-12T04:23:36",
        "created_date": "2012-03-18T18:18:00"
    },  ... ],
    "pools": {...},
    "things": {
        "5530786": {...},
        "18257605": {...},
        "5530669": {...},
        "5530868": {...},
        "34942014": {...},
        "5530775": {...},
        "5530964": {...},
        "5530906": {...},
        "17387198": {...},
        "5530693": {...}
    }
}
```
## /api/course/get
Returns ...
### Parameters
none
### Example Request
```
GET http://www.memrise.com/api/course/get/?course_id=12350
```
### Example Response
```
{
    "course": {
        "photo_small": "http://d2rhekw5qr4gcj.cloudfront.net/img/100sqf/from/uploads/course_photos/EM2.png",
        "description": "Vocabulary from a language school in Hong Kong: http://ecgroup.com.hk/page.php?id=em-course_levels",
        "creator": {...},
        "photo": "http://static.memrise.com/uploads/course_photos/EM2.png",
        "levels": [{
            "index": 1,
            "kind": 1,
            "title": "B1L1 Voc. (Translation)",
            "url": "/course/12350/executive-mandarin/1/",
            "pool_id": 13535,
            "column_b": 1,
            "column_a": 2,
            "course_id": 12350,
            "id": 128791
        },
        ...
        {
            "index": 118,
            "kind": 1,
            "title": "B3L8 (Pronunciation)",
            "url": "/course/12350/executive-mandarin/118/",
            "pool_id": 13535,
            "column_b": 1,
            "column_a": 2,
            "course_id": 12350,
            "id": 1897782
        }],
        "num_levels": 118,
        "id": 12350,
        "num_things": 2572,
        "target": {
            "index": 1044,
            "name": "Chinese",
            "photo": "http://static.memrise.com/uploads/category_photos/DemoFlags-01.png",
            "slug": "chinese-4",
            "parent_id": 612,
            "id": 547
        },
        "num_learners": 44,
        "name": "Executive Mandarin",
        "url": "/course/12350/executive-mandarin/",
        "photo_large": "http://d2rhekw5qr4gcj.cloudfront.net/img/400sqf/from/uploads/course_photos/EM2.png",
        "price_in_cents": 0,
        "slug": "executive-mandarin",
        "source": {
            "index": 1051,
            "name": "English",
            "photo": "http://static.memrise.com/uploads/language_photos/Flags_EnglandUSA.png",
            "slug": "english",
            "parent_id": 578,
            "id": 6
        }
    }
}
```
## /api/level/get
Returns ...
### Parameters
none
### Example Request
```
GET http://www.memrise.com/api/level/get/?level_id=1897782
```
### Example Response
```
{
    "level": {
        "index": 118,
        "kind": 1,
        "title": "B3L8 (Pronunciation)",
        "url": "/course/12350/executive-mandarin/118/",
        "pool_id": 13535,
        "column_b": 1,
        "column_a": 2,
        "course_id": 12350,
        "id": 1897782
    }
}
```
## /
Returns ...
### Parameters
none
### Example Request
```
GET http://www.memrise.com/api/pool/get/?pool_id=13535
```
### Example Response
```
{
    "pool": {
        "can_curate": true,
        "name": "Mandarin",
        "can_moderate": true,
        "attributes": {
            "1": {
                "kind": "text",
                "show_at_tests": true,
                "label": "Part of Speech"
            },
            "4": {
                "kind": "text",
                "show_at_tests": false,
                "label": "Measure Word"
            }
        },
        "id": 13535,
        "columns": {
            "1": {
                "kind": "text",
                "typing_disabled": true,
                "typing_strict": false,
                "label": "Word",
                "always_show": true,
                "classes": ["bigger"],
                "keyboard": "",
                "tapping_disabled": false
            },
            "2": {
                "kind": "text",
                "typing_disabled": true,
                "typing_strict": false,
                "label": "Definition",
                "always_show": true,
                "classes": [],
                "keyboard": "",
                "tapping_disabled": true
            },
            "3": {
                "kind": "text",
                "typing_disabled": true,
                "typing_strict": false,
                "label": "Pronunciation",
                "always_show": true,
                "classes": [],
                "keyboard": "",
                "tapping_disabled": true
            },
            "4": {
                "kind": "audio",
                "typing_disabled": false,
                "typing_strict": false,
                "label": "Audio",
                "always_show": false,
                "classes": [],
                "keyboard": "",
                "tapping_disabled": false
            }
        }
    }
}
```
## /api/course/learning
Returns ...
### Parameters
none
### Example Request
```
GET http://www.memrise.com/api/course/learning/?course_ids[]=8451&course_ids[]=12350&course_ids[]=150701&course_ids[]=242&course_ids[]=983&course_ids[]=1190&course_ids[]=1165&with_progress=true
```
### Example Response
```
{
    "courses": [{
        "photo_small": "http://d2rhekw5qr4gcj.cloudfront.net/img/100sqf/from/uploads/course_photos/EM2.png",
        "description": "Vocabulary from a language school in Hong Kong: http://ecgroup.com.hk/page.php?id=em-course_levels",
        "photo": "http://static.memrise.com/uploads/course_photos/EM2.png",
        "num_ready_to_water": 354,
        "percent_complete": 98,
        "num_levels": 118,
        "id": 12350,
        "num_things": 2572,
        "num_learners": 44,
        "name": "Executive Mandarin",
        "url": "/course/12350/executive-mandarin/",
        "photo_large": "http://d2rhekw5qr4gcj.cloudfront.net/img/400sqf/from/uploads/course_photos/EM2.png",
        "price_in_cents": 0,
        "slug": "executive-mandarin"
    },
    ...
    {
        "photo_small": "http://d2rhekw5qr4gcj.cloudfront.net/img/100sqf/from/uploads/iset_photos/flags-of-the-world-2_120226_2254_47.gif",
        "description": "Learn the flags of the world.",
        "photo": "http://static.memrise.com/uploads/iset_photos/flags-of-the-world-2_120226_2254_47.gif",
        "num_ready_to_water": 30,
        "percent_complete": 15,
        "num_levels": 13,
        "id": 13049,
        "num_things": 194,
        "num_learners": 653,
        "name": "Flags of the World",
        "url": "/course/13049/flags-of-the-world-3/",
        "photo_large": "http://d2rhekw5qr4gcj.cloudfront.net/img/400sqf/from/uploads/iset_photos/flags-of-the-world-2_120226_2254_47.gif",
        "price_in_cents": 0,
        "slug": "flags-of-the-world-3"
    }]
}
```
## /api/category/learning
Returns ...
### Parameters
none
### Example Request
```
GET http://www.memrise.com/api/category/learning/?with_num_ready_to_water=true
```
### Example Response
```
{
    "categories": [{
        "index": 979,
        "name": "Cantonese",
        "num_courses": 2,
        "photo": "http://static.memrise.com/uploads/category_photos/DemoFlags-01.png",
        "slug": "cantonese",
        "parent_id": 612,
        "num_ready_to_water": 55,
        "id": 548
    },
    ...
    {
        "index": 1045,
        "name": "Russian",
        "num_courses": 1,
        "photo": "http://static.memrise.com/uploads/language_photos/DemoFlags-20_copy.png",
        "slug": "russian",
        "parent_id": 584,
        "num_ready_to_water": 27,
        "id": 10
    }]
}
```
## /ajax/leaderboard/mempals
Returns ...
### Parameters
none
### Example Request
```
GET http://www.memrise.com/ajax/leaderboard/mempals/?how_many=50&row_template=full&period=week
```
### Example Response
```
{
    "rendered": "... LOTS OF HTML ...",
    "success": true
}
```