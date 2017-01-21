## POST /api/products

### Request (`application/json`)
```json
{
    "name": "갤럭시 S7"
}
```

### Response
201 Created

## POST /api/products/172/reviews

### Request (`application/json`)
```json
{
    "url": "http://m.ppomppu.co.kr/new/bbs_view.php?id=phone&no=3226733"
}
```

### Response
204 No Content

## GET /api/products/172

### Response (`application/json`)
```json
{
    "name": "갤럭시 S7",
    "keywords": [
        {
            "name": "배터리",
            "type": "good",
            "reviews": [
                {
                    "phrase": "감동적인 배터리 : 50% 상태에서 외출해도 두렵지 않아!!",
                    "source": "http://m.ppomppu.co.kr/new/bbs_view.php?id=phone&no=3226733"
                }
            ]
        },
        {
            "name": "방수",
            "type": "good",
            "reviews": [
                {
                    "phrase": "모험심을 유발하는 방수 : 욕조에서 유투브 보는 꿀재미",
                    "source": "http://m.ppomppu.co.kr/new/bbs_view.php?id=phone&no=3226733"
                },
                {
                    "phrase": "방수는 뭔가 게임에서 쉴드아이템 낀 느낌이 들어요. 뭔가 든든한 느낌",
                    "source": "http://m.ppomppu.co.kr/new/bbs_view.php?id=phone&no=3215404"
                }
            ]
        },
        {
            "name": "발열",
            "type": "bad",
            "reviews": [
                {
                    "phrase": "자비 없는 발열 : 메탈범퍼까지 뜨겁게 달구는 화끈함!",
                    "source": "http://m.ppomppu.co.kr/new/bbs_view.php?id=phone&no=3226733"
                },
                {
                    "phrase": "발열문제 = 일체형이라서그런지 노트2 3배정도 뜨거움",
                    "source": "http://m.ppomppu.co.kr/new/bbs_view.php?id=phone&no=3200885"
                }
            ]
        },
        {
            "name": "셀카",
            "type": "bad",
            "reviews": [
                {
                    "phrase": "셀카가 별로에요.",
                    "source": "http://m.ppomppu.co.kr/new/bbs_view.php?id=phone&no=3215404"
                }
            ]
        }
    ],
    "_links": {
        "self": {
            "href": "/api/products/172"
        }
    }
}
```

## GET /api/products/search/findByKeywords?keyword=배터리,방수
```json
[
    {
        "name": "갤럭시 S7",
        "keywords": [
            {
                "name": "배터리",
                "reviews": [
                    {
                        "type": "good",
                        "phrase": "감동적인 배터리 : 50% 상태에서 외출해도 두렵지 않아!!",
                        "source": "http://m.ppomppu.co.kr/new/bbs_view.php?id=phone&no=3226733"
                    }
                ]
            },
            {
                "name": "방수",
                "reviews": [
                    {
                        "type": "good",
                        "phrase": "모험심을 유발하는 방수 : 욕조에서 유투브 보는 꿀재미",
                        "source": "http://m.ppomppu.co.kr/new/bbs_view.php?id=phone&no=3226733"
                    },
                    {
                        "type": "good",
                        "phrase": "방수는 뭔가 게임에서 쉴드아이템 낀 느낌이 들어요. 뭔가 든든한 느낌",
                        "source": "http://m.ppomppu.co.kr/new/bbs_view.php?id=phone&no=3215404"
                    }
                ]
            },
            {
                "name": "발열",
                "reviews": [
                    {
                        "type": "bad",
                        "phrase": "자비 없는 발열 : 메탈범퍼까지 뜨겁게 달구는 화끈함!",
                        "source": "http://m.ppomppu.co.kr/new/bbs_view.php?id=phone&no=3226733"
                    },
                    {
                        "type": "bad",
                        "phrase": "발열문제 = 일체형이라서그런지 노트2 3배정도 뜨거움",
                        "source": "http://m.ppomppu.co.kr/new/bbs_view.php?id=phone&no=3200885"
                    }
                ]
            },
            {
                "name": "셀카",
                "reviews": [
                    {
                        "type": "bad",
                        "phrase": "셀카가 별로에요.",
                        "source": "http://m.ppomppu.co.kr/new/bbs_view.php?id=phone&no=3215404"
                    }
                ]
            }
        ],
        "_links": {
            "self": {
                "href": "/api/products/172"
            }
        }
    }
]
```

## GET /api/keywords

```json
[
    "배터리",
    "방수",
    "발열",
    "셀카"
]
```