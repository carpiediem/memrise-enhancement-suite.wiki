# Access
The Memrise API was designed for internal use only.  It currently has no limitations on its use like authentication and rate limiting.  Please use the API responsibly to avoid overwhelming Memrise's servers.

# Endpoints
The following URLs provide access to Memrise data:
* [/api/thing/get](#apithingget)

## /api/thing/get
Returns a specified number of "high-value" Bitlinks that are popular across bitly at this particular moment.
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