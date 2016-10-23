# Access
The Memrise API was designed for internal use only.  It currently has no limitations on its use like authentication and rate limiting.  However, many of the endpoints are only accessible if you are logged into a Memrise account on the same browser.  Please use the API responsibly to avoid overwhelming Memrise's servers.

# Endpoints
Publicly-Available Data:
* [/api/pool/get](https://github.com/carpiediem/memrise-enhancement-suite/wiki/Unofficial-Documentation-for-the-Memrise-API#apipoolget)
* [/api/level/get](https://github.com/carpiediem/memrise-enhancement-suite/wiki/Unofficial-Documentation-for-the-Memrise-API#apilevelget)
* [/api/thing/get](https://github.com/carpiediem/memrise-enhancement-suite/wiki/Unofficial-Documentation-for-the-Memrise-API#apithingget)
* [/api/user/get](https://github.com/carpiediem/memrise-enhancement-suite/wiki/Unofficial-Documentation-for-the-Memrise-API#apiuserget)
* [/api/mem/get](https://github.com/carpiediem/memrise-enhancement-suite/wiki/Unofficial-Documentation-for-the-Memrise-API#apimemget)
* [/api/mem/get_many_for_thing](https://github.com/carpiediem/memrise-enhancement-suite/wiki/Unofficial-Documentation-for-the-Memrise-API#apimemget_many_for_thing)
* /ajax/browse/ (TBD)
* /ajax/leaderboard/course/*/

User-Specific Statistics:
* [/api/course/learning](https://github.com/carpiediem/memrise-enhancement-suite/wiki/Unofficial-Documentation-for-the-Memrise-API#apicourselearning)
* [/api/category/learning](https://github.com/carpiediem/memrise-enhancement-suite/wiki/Unofficial-Documentation-for-the-Memrise-API#apicategorylearning)
* /ajax/pool/search
* [/ajax/user/mempals_following](https://github.com/carpiediem/memrise-enhancement-suite/wiki/Unofficial-Documentation-for-the-Memrise-API#ajaxusermempals_following)
* [/ajax/leaderboard/mempals](https://github.com/carpiediem/memrise-enhancement-suite/wiki/Unofficial-Documentation-for-the-Memrise-API#ajaxleaderboardmempals)
* [/ajax/level/editing_html](https://github.com/carpiediem/memrise-enhancement-suite/wiki/Unofficial-Documentation-for-the-Memrise-API#ajaxlevelediting_html)
* [/api/thing/stats](https://github.com/carpiediem/memrise-enhancement-suite/wiki/Unofficial-Documentation-for-the-Memrise-API#apithingstats)
* [/ajax/metrics/learning_streak_graph](https://github.com/carpiediem/memrise-enhancement-suite/wiki/Unofficial-Documentation-for-the-Memrise-API#ajaxmetricslearning_streak_graph)
* [/ajax/metrics/ltm_graph](https://github.com/carpiediem/memrise-enhancement-suite/wiki/Unofficial-Documentation-for-the-Memrise-API#ajaxmetricsltm_graph)
* [/ajax/metrics/fancy_tests_graph](https://github.com/carpiediem/memrise-enhancement-suite/wiki/Unofficial-Documentation-for-the-Memrise-API#ajaxmetricsfancy_tests_graph)

Session-Related Data:
* [/ajax/session](https://github.com/carpiediem/memrise-enhancement-suite/wiki/Unofficial-Documentation-for-the-Memrise-API#ajaxsession)

Making Changes to Memrise:
* [/api/garden/register](https://github.com/carpiediem/memrise-enhancement-suite/wiki/Unofficial-Documentation-for-the-Memrise-API#apigardenregister)
* [/api/mem/choose](https://github.com/carpiediem/memrise-enhancement-suite/wiki/Unofficial-Documentation-for-the-Memrise-API#apimemchoose)
* [/ajax/session_end](https://github.com/carpiediem/memrise-enhancement-suite/wiki/Unofficial-Documentation-for-the-Memrise-API#ajaxsession_end)
* /ajax/premium/ignore_difficult_item/ TBD
* /ajax/premium/toggle_star_item/ TBD
* /api/thinguser/ignore/ TBD

Defunct:
* [/api/course/get](https://github.com/carpiediem/memrise-enhancement-suite/wiki/Unofficial-Documentation-for-the-Memrise-API#apicourseget)

## /api/pool/get
Returns information about a specific database of things (e.g. a language).
### Parameters
pool_id - an integer representing a specific pool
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
## /api/level/get
Returns information about a specific level within a course.  This does not include a list of things in the level.  Column A indicates the column of the pool used for question prompts.  Column B indicates the column of the pool used for responses.
### Parameters
level_id - an integer representing a specific level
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
## /api/user/get
Returns information about a specific Memrise user.
### Parameters
user_id - an integer representing a specific user
with_leaderboard - a boolean value that controls whether or not the number of points earned by the user is included in the response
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
        "email": null,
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
## /api/mem/get
Returns information required to render a specific mem.
### Parameters
mem_id - an integer representing a specific mem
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
    }
}
```
## /api/mem/get_many_for_thing
Returns an array of mems that are used to remember a specific thing.  
### Parameters
thing_id - an integer representing a specific "thing" (e.g. word) in the Memrise database
column_a - ignored by server (this could hypothetically be used to distinguish "definition" mems from "pronunciation" mems
column_b - ignored by server (this could hypothetically be used to distinguish "definition" mems from "pronunciation" mems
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
        "author": {...},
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
        "author": {...},
        "absolute_url": "/mem/839073/qing-qi-ri/",
        "image_output_url": "",
        "text": "qing qi ri",
        "cre": "2013-03-14T13:21:44",
        "flagged": false
    }]
}
```
## /ajax/browse/
### Parameters

### Example Request
```
http://www.memrise.com/ajax/browse/?q=language&sort=featured&s_cat=english&page=2
```
### Example Response
```
{
    "content": ... STRING OF HTML ...,
    "has_next": true,
    "page": 2,
    "success": true
}
```
## /ajax/leaderboard/course/*/
### Parameters

### Example Request
```
GET http://www.memrise.com/ajax/leaderboard/course/77958/?how_many=150&row_template=full&period=alltime&_=1415158106661
```
### Example Response
```
{
    "rendered": ... STRING OF HTML ...,
    "success": true
}
```
## /api/course/learning
Returns details for an array of Memrise courses.  The IDs usually correspond to the courses in which the current user is enrolled.
### Parameters
course_ids[] - integers representing specific courses (optional; if none are listed, then all of the current user's courses are returned)

with_progress - a boolean value that controls whether or not progress statistics for the current user are included in the response (default: false)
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
Returns an array of all categories included among the current user's enrolled courses.
### Parameters
with_num_ready_to_water - a boolean value that controls whether or not progress statistics for the current user are included in the response (default: false)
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
## /ajax/pool/search
Returns an array of things within a target pool that match the search string.
### Parameters
pool_id: TBD

original_only: TBD

columns: TBD

exclude_thing_ids: TBD
### Example Request
```
GET http://www.memrise.com/ajax/pool/search/?pool_id=476079&original_only=false&columns=%7B%223%22%3A%22zhang%22%7D&exclude_thing_ids=%5B%2243459459%22%2C%2243459489%22%2C%2243547303%22%2C%2243460300%22%2C%2243547342%22%2C%2243547355%22%2C%2243547371%22%2C%2243547398%22%2C%2243547410%22%2C%2243547773%22%2C%2243454911%22%2C%2243547819%22%2C%2243547425%22%2C%2243547459%22%2C%2243547527%22%2C%2243547727%22%2C%2243454850%22%2C%2243547870%22%5D
```
### Example Response
```
{
    "original_things": [{
        "attributes": {
            "1": {
                "val": {}
            },
            "2": {
                "val": "noun"
            }
        },
        "creator_id": null,
        "id": 13926916,
        "columns": {
            "1": {
                "accepted": ["Zhang "],
                "alts": [],
                "typing_corrects": {},
                "val": "\u9123",
                "choices": []
            },
            "2": {
                "accepted": [],
                "alts": [],
                "typing_corrects": {},
                "val": "place name",
                "choices": []
            },
            "3": {
                "accepted": [],
                "alts": [],
                "typing_corrects": {},
                "val": "zhang1",
                "choices": []
            },
            "4": {
                "accepted": [],
                "alts": [],
                "typing_corrects": {},
                "val": [],
                "choices": []
            }
        },
        "pool_id": 84724
    }, {
        "attributes": {
            "1": {
                "val": {}
            },
            "2": {
                "val": "noun, name"
            }
        },
        "creator_id": null,
        "id": 13960228,
        "columns": {
            "1": {
                "accepted": ["Zhang "],
                "alts": [],
                "typing_corrects": {
                    "3": ["Zhang ", "\u5f20", "\u9123", "\u7350", "\u748b", "\u87d1", "\u5f70", "\u6f33", "\u5adc", "\u6a1f"]
                },
                "val": "\u7ae0",
                "choices": ["\u87e5", "\u5dfd", "\u8bf4\u9053", "\u8bd5\u5c1d", "\u5e72\u71e5\u5242", "\u62e5\u62a4", "\u8089\u9798", "\u956d\u690d\u5165\u7ba1", "\u6bcd\u83ca\u9187", "\u8102\u819c\u708e"]
            },
            "2": {
                "accepted": [],
                "alts": [],
                "typing_corrects": {
                    "3": ["river deer", "husbands parent", "place name", "cockroach", "manifest", "to stretch", "camphor", "ancient stone ornament", "name of a river"]
                },
                "val": "chapter",
                "choices": ["salacetos", "scape", "buttstrap", "memorytron", "bearder", "to call", "makecurve", "Lujiang", "clever", "to clutch"]
            },
            "3": {
                "accepted": [],
                "alts": [],
                "typing_corrects": {},
                "val": "zhang1",
                "choices": ["bang3", "ye4", "xiong1", "yin3 jiu3", "dang3 yu3", "ji2 zhi4", "cha2 yu2", "ni4 gu3", "mai4 er3 deng1 ne5", "mao2 pi2 wen2"]
            },
            "4": {
                "accepted": [],
                "alts": [],
                "typing_corrects": {},
                "val": [{
                    "url": "http://static.memrise.com/uploads/audio/13110807185834_75371_6ecb8.mp3",
                    "id": 1
                }],
                "choices": [{
                    "url": "http://static.memrise.com.s3.amazonaws.com/uploads/audio/13110807190004_72902_c4a79.mp3",
                    "id": 1
                }]
            }
        },
        "pool_id": 84724
    }],
    "things": [{
        "attributes": {
            "1": {
                "val": {
                    "moderated": "130315_1731_59"
                }
            },
            "2": {
                "val": "noun"
            }
        },
        "creator_id": 31715,
        "id": 43454932,
        "columns": {
            "1": {
                "accepted": [],
                "alts": [],
                "typing_corrects": {
                    "2": ["\u4f09", "\u592b", "\u8001\u516c"]
                },
                "val": "\u4e08\u592b",
                "choices": ["\u4e2d\u79cb\u8282", "\u5b57\u5178", "\u8fdb\u6b65", "\u53d4\u53d4", "\u76d2", "\u897f\u96c5\u56fe", "\u670b\u53cb", "\u70ed\u95f9", "\u5357\u975e", "\u4ee5\u4e3a"]
            },
            "2": {
                "accepted": [],
                "alts": [],
                "typing_corrects": {},
                "val": "husband",
                "choices": ["to send", "continuous", "experience", "coach", "the same", "main", "to think", "Malaysia", "angry", "only just"]
            },
            "3": {
                "accepted": [],
                "alts": [],
                "typing_corrects": {
                    "2": ["lao3 gong1", "kang4", "fu1"]
                },
                "val": "zhang4 fu5",
                "choices": ["zhao4 gu5", "sheng1 qi4", "feng1 fu4", "yue1 hui4", "kan4 qi3 lai2", "cong2 bu4", "nan2 fei1", "bu4 men2", "pu3 tong1", "fen1 gong1 si1"]
            },
            "4": {
                "accepted": [],
                "alts": [],
                "typing_corrects": {},
                "val": [{
                    "url": "http://static.memrise.com/uploads/audio/13110807185835_15610_659a5.mp3",
                    "id": 1
                }, {
                    "url": "http://static.memrise.com/uploads/audio/32000101209113940.mp3",
                    "id": 2
                }, {
                    "url": "uploads/things/audio/13999526_1364230554101.mp3",
                    "id": 3
                }],
                "choices": [{
                    "url": "http://static.memrise.com/uploads/audio/32000101211164404.mp3",
                    "id": 1
                }, {
                    "url": "http://static.memrise.com/uploads/audio/13110807183714_16142_2a504.mp3",
                    "id": 1
                }, {
                    "url": "http://static.memrise.com/uploads/audio/32000101209111036.mp3",
                    "id": 1
                }, {
                    "url": "http://static.memrise.com/uploads/audio/13110807184509_26748_2897b.mp3",
                    "id": 1
                }, {
                    "url": "uploads/things/audio/43454372_141108_0604_46.mp3",
                    "id": 1
                }, {
                    "url": "uploads/things/audio/43454420_141108_0605_37.mp3",
                    "id": 1
                }, {
                    "url": "http://static.memrise.com/uploads/audio/13110807183111_16040_572f6.mp3",
                    "id": 1
                }, {
                    "url": "http://static.memrise.com/uploads/audio/32000101209132905.mp3",
                    "id": 1
                }, {
                    "url": "http://static.memrise.com/uploads/audio/13110807184508_16212_70bf1.mp3",
                    "id": 1
                }, {
                    "url": "http://static.memrise.com/uploads/audio/32000101209104939.mp3",
                    "id": 1
                }]
            }
        },
        "pool_id": 476079
    }],
    "pool": {
        "can_curate": true,
        "name": "Chinese",
        "can_moderate": true,
        "attributes": {
            "1": {
                "kind": "json",
                "show_at_tests": false,
                "label": "dictionary_meta"
            },
            "2": {
                "kind": "text",
                "show_at_tests": false,
                "label": "Part of Speech"
            }
        },
        "id": 476079,
        "columns": {
            "1": {
                "kind": "text",
                "typing_disabled": true,
                "typing_strict": false,
                "label": "Chinese",
                "always_show": false,
                "classes": [],
                "keyboard": "",
                "tapping_disabled": false
            },
            "2": {
                "kind": "text",
                "typing_disabled": false,
                "typing_strict": false,
                "label": "English",
                "always_show": false,
                "classes": [],
                "keyboard": "",
                "tapping_disabled": false
            },
            "3": {
                "kind": "text",
                "typing_disabled": false,
                "typing_strict": false,
                "label": "Pinyin",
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
    "success": true,
    "mapping": {
        "attributes": {
            "1": 1,
            "2": 2
        },
        "columns": {
            "1": 1,
            "2": 2,
            "3": 3,
            "4": 4
        }
    }
}
```
## /ajax/user/mempals_following
Returns an array of all the Memrise users that a specified user is following.
### Parameters
user_id - an integer representing a specific user
### Example Request
```
GET http://www.memrise.com/ajax/user/mempals_following/?user_id=31715
```
### Example Response
```
{
    "following": [{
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
        "num_following": 23,
    },
    ...
    ],
    "success": true
}
```
## /ajax/leaderboard/mempals
Returns a string of HTML that can be used to render the [Mempal leaderboard](http://www.memrise.com/home/leaderboard/) (based on who the current user is following).
### Parameters
how_many - an integer for the number of users to be included in the response
row_template - the format of the list (e.g. "full", "mini")
period - the time interval over which points are summed (e.g. "week", "month", "alltime")
### Example Request
```
GET http://www.memrise.com/ajax/leaderboard/mempals/?how_many=50&row_template=full&period=week
```
### Example Response
```
{
    "rendered": ... STRING OF HTML ...,
    "success": true
}
```
## /ajax/level/editing_html
Returns a string of HTML that can be used to render the level editing page (including all things in the level).
### Parameters
level_id - an integer representing a specific level
### Example Request
```
GET http://www.memrise.com/ajax/level/editing_html/?level_id=128791
```
### Example Response
```
{
    "rendered": ... STRING OF HTML ...,
    "success": true
}
```
## /api/thing/stats
Returns the current user's progress statistics for a list things.
### Parameters
thing_ids - an array of integers representing specific Memrise things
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
Returns data necessary to draw the ["Last 10,000 tests shown by Time of Day" graph](http://static.memrise.com/uploads/discuss/6071818000141023203450.png).  This is meant to be a Premium feature, but the API is actually accessible to all Memrise users.  The full response includes a 96-element array with statistics fit into 15-minute intervals.  Each element says how many questions were answered at that time of day (correctly, partially correctly, and incorrectly) and average amount of time (in seconds) that you spent thinking about each question (again, broken down by the correctness of the answer).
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
## /ajax/session
Returns information needed to render & execute a watering or growing session.
### Parameters
session_slug - A string specifying the type of session to be executed (e.g. grow, water_level, water_course, water_category, review, review_difficult_things)
course_id - the integer corresponding with a specific Memrise course (only for grow, water_level, water_course, & review sessions)
level_index - the integer corresponding with a specific level in the course (only for grow, water_level, & review sessions)
target_slug - a string specifying a category to be tested (only for water_category sessions)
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
## /api/mem/choose
Changes the mem assigned to a particular thing for the current user.
### Parameters
thing_id - an integer representing a specific thing in the Memrise database that the mem should be associated with
column_a - an integer representing the column in the current pool used for question responses
column_b - an integer representing the column in the current pool used for question prompts
mem_id - an integer representing the specific mem chosen by the current user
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
## /ajax/session_end
Submits the number of points earned by the current user in the session that just finished & returns information for the button to be displayed in the end of session box.
### Parameters
session_params - A JSON object specifying the course and session type
total_points - an integer representing the number of normal points earned
accuracy_bonus - an integer representing the number of bonus points earned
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




## /api/course/get
[NO LONGER WORKING] Returns information about a specific course.
### Parameters
course_id - an integer representing a specific Memrise course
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